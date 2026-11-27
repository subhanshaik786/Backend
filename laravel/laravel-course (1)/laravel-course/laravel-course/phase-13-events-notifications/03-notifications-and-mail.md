# Phase 13 · Lesson 3 — Notifications & Mail

> **Phase 13 — Events, Notifications & Mail** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Use the notification system's multi-channel routing (`via()`: mail, database, broadcast, SMS, Slack)
- [ ] Implement database notifications: table, read state, unread counts in Inertia shared props
- [ ] Build Mailables — markdown mails, attachments (payslip PDF), proper envelope/content structure
- [ ] Configure mail drivers (SMTP, SES) and design failover
- [ ] Queue notifications and mail correctly
- [ ] Implement per-user notification preferences — the enterprise pattern
- [ ] Send on-demand notifications to non-users
- [ ] Test everything with `Notification::fake` and `Mail::fake`

## Why This Topic Exists

"Notify the employee" sounds like one requirement. In production it explodes into five: an email for the record, an in-app bell item so it's visible at next login, a real-time toast if they're online now, maybe an SMS for payroll-critical alerts, and a Slack message to the HR channel. Writing each of those against its own API — Mailer here, DB insert there, broadcast somewhere else — scatters one business fact ("your leave was approved") across four subsystems with four failure modes.

Laravel's notification layer solves exactly this: **one class per business message, one `via()` decision about where it goes**. Channels are pluggable, per-user preferences become a `via()` lookup, and the whole surface is fakeable in tests. Mailables remain the right tool where email *is* the product (rich documents like payslips); notifications orchestrate the fan-out.

## Theory

### 1. The Notification System — via() and Channels

```bash
php artisan make:notification LeaveRequestDecided
```

```php
final class LeaveRequestDecided extends Notification implements ShouldQueue
{
    use Queueable;

    public function __construct(
        public LeaveRequest $leaveRequest,
        public string $decision,                     // 'approved' | 'rejected'
    ) {}

    // THE routing decision — per notifiable, per notification
    public function via(object $notifiable): array
    {
        return $notifiable->notificationChannelsFor('leave_decisions');
        // e.g. ['mail', 'database', 'broadcast'] — preferences pattern in §6
    }

    public function toMail(object $notifiable): MailMessage
    {
        return (new MailMessage)
            ->subject("Leave request {$this->decision}")
            ->greeting("Hello {$notifiable->name},")
            ->line("Your {$this->leaveRequest->type->label()} leave from "
                 . "{$this->leaveRequest->starts_on->toFormattedDateString()} was {$this->decision}.")
            ->action('View request', route('leave-requests.show', $this->leaveRequest))
            ->line('Contact HR if you have questions.');
    }

    public function toDatabase(object $notifiable): array
    {
        return [
            'leave_request_id' => $this->leaveRequest->id,
            'decision'         => $this->decision,
            'type'             => $this->leaveRequest->type->value,
            'from'             => $this->leaveRequest->starts_on->toDateString(),
            'message'          => "Your leave request was {$this->decision}.",
        ];
    }

    public function toBroadcast(object $notifiable): BroadcastMessage
    {
        return new BroadcastMessage([
            'message'  => "Leave request {$this->decision}",
            'link'     => route('leave-requests.show', $this->leaveRequest),
        ]);
    }
}

// Sending
$employee->user->notify(new LeaveRequestDecided($leave, 'approved'));
Notification::send($hrTeamUsers, new MonthlyPayrollCompleted($run));   // many notifiables
```

Channel overview:

| Channel | via() key | Message method | Backing |
|---|---|---|---|
| Email | `mail` | `toMail(): MailMessage\|Mailable` | configured mailer |
| In-app | `database` | `toDatabase(): array` | `notifications` table |
| Real-time | `broadcast` | `toBroadcast(): BroadcastMessage` | Reverb/Echo (Lesson 2) |
| SMS | `vonage` | `toVonage(): VonageMessage` | `laravel/vonage-notification-channel` |
| Slack | `slack` | `toSlack(): SlackMessage` | `laravel/slack-notification-channel` |

```php
// SMS (Vonage) — terse, actionable, for critical items only
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)->content(
        "Payroll alert: your {$this->leaveRequest->type->label()} leave was {$this->decision}."
    );
}
// The notifiable declares its number:
public function routeNotificationForVonage(Notification $n): string
{
    return $this->phone_e164;
}

// Slack — ops/HR channels, block kit supported
public function toSlack(object $notifiable): SlackMessage
{
    return (new SlackMessage)
        ->text("Leave {$this->decision}: {$this->leaveRequest->employee->full_name}")
        ->headerBlock('Leave decision')
        ->sectionBlock(fn ($b) => $b->text("*{$this->leaveRequest->type->label()}* — {$this->decision}"));
}
```

### 2. Database Notifications

```bash
php artisan make:notifications-table && php artisan migrate
# table: id (uuid), type, notifiable morphs, data (json), read_at, timestamps
```

The `Notifiable` trait gives users the relations and read-state API:

```php
$user->notifications;                        // all, newest first
$user->unreadNotifications;                  // read_at IS NULL
$user->unreadNotifications()->count();

$notification->markAsRead();                 // sets read_at
$user->unreadNotifications->markAsRead();    // bulk
$user->notifications()->where('id', $id)->update(['read_at' => now()]);
```

**Unread count in Inertia shared props** — the bell badge on every page:

```php
// app/Http/Middleware/HandleInertiaRequests.php
public function share(Request $request): array
{
    return [
        ...parent::share($request),
        'auth' => [
            'user' => $request->user()?->only('id', 'name', 'avatar_url'),
            'unreadNotifications' => fn () =>          // lazy: evaluated per request, cheap COUNT
                $request->user()?->unreadNotifications()->count() ?? 0,
        ],
    ];
}
```

```vue
<!-- Bell in the persistent layout -->
<script setup>
import { usePage, router } from '@inertiajs/vue3'
import { computed } from 'vue'

const unread = computed(() => usePage().props.auth.unreadNotifications)

// Real-time bump: notification's broadcast channel (Lesson 2 wiring, layout-level subscription)
window.Echo.private(`App.Models.User.${usePage().props.auth.user.id}`)
    .notification(() => router.reload({ only: ['auth'] }))
</script>

<template>
    <button class="relative" @click="router.visit(route('notifications.index'))">
        <BellIcon />
        <span v-if="unread" class="absolute -top-1 -right-1 rounded-full bg-red-600 px-1.5 text-xs text-white">
            {{ unread > 99 ? '99+' : unread }}
        </span>
    </button>
</template>
```

Pattern summary: **database row = durable truth** (survives offline users), **broadcast = instant delivery hint**, and the Inertia partial reload keeps the badge honest without a bespoke API.

### 3. Mail — Mailables, Markdown, Attachments

Notifications' `toMail` covers transactional one-liners. When the email itself is the document — payslips, offer letters, invoices — build a Mailable:

```bash
php artisan make:mail PayslipIssued --markdown=mail.payslips.issued
```

```php
final class PayslipIssued extends Mailable implements ShouldQueue
{
    use Queueable, SerializesModels;

    public function __construct(
        public Employee $employee,
        public Payslip $payslip,
    ) {}

    public function envelope(): Envelope
    {
        return new Envelope(
            subject: "Payslip for {$this->payslip->period}",
            tags: ['payslip'],                          // provider-side analytics (SES/Mailgun)
            metadata: ['tenant' => (string) $this->employee->tenant_id],
        );
    }

    public function content(): Content
    {
        return new Content(
            markdown: 'mail.payslips.issued',
            with: [
                'name'   => $this->employee->full_name,
                'period' => $this->payslip->period,
                'netPay' => $this->payslip->net_pay_formatted,
            ],
        );
    }

    public function attachments(): array
    {
        return [
            // Straight from the disk where Phase 11 archived it — no temp files
            Attachment::fromStorageDisk($this->payslip->disk, $this->payslip->path)
                ->as("payslip-{$this->payslip->period}.pdf")
                ->withMime('application/pdf'),
        ];
    }
}

// Sending
Mail::to($employee->user)->send(new PayslipIssued($employee, $payslip));
```

```blade
{{-- resources/views/mail/payslips/issued.blade.php --}}
<x-mail::message>
# Payslip — {{ $period }}

Hello {{ $name }}, your payslip for **{{ $period }}** is attached.

Net pay: **{{ $netPay }}**

<x-mail::button :url="route('payslips.index')">
View in portal
</x-mail::button>

Regards,<br>
{{ config('app.name') }} HR
</x-mail::message>
```

Markdown mails give you tested, responsive templates (`mail::message`, `mail::button`, `mail::table`) — customizable once via `php artisan vendor:publish --tag=laravel-mail`. Attachment sources: `fromStorageDisk` (best — works with S3), `fromPath`, and `fromData(fn () => $pdfBytes, 'name.pdf')` for in-memory generation.

### 4. Mail Drivers, SES, Failover

```php
// config/mail.php
'default' => env('MAIL_MAILER', 'failover'),

'mailers' => [
    'ses' => ['transport' => 'ses'],
    'postmark' => ['transport' => 'postmark'],
    'smtp' => [
        'transport' => 'smtp',
        'host' => env('MAIL_HOST'), 'port' => env('MAIL_PORT', 587),
        'username' => env('MAIL_USERNAME'), 'password' => env('MAIL_PASSWORD'),
    ],

    // Try SES; if it throws, transparently try Postmark, then SMTP
    'failover' => [
        'transport' => 'failover',
        'mailers' => ['ses', 'postmark', 'smtp'],
    ],
],
```

Production notes:

- **SES**: verify the sending domain (DKIM), request production access (out of sandbox), set `AWS_*` credentials or an IAM role with `ses:SendRawEmail`. Watch bounce/complaint rates — SES suspends accounts that ignore them; subscribe SNS topics for bounces and mark addresses undeliverable.
- **Deliverability is DNS**: SPF, DKIM, and DMARC records, or enterprise spam filters will eat your payslips regardless of code quality.
- **Failover ≠ load balancing**: `failover` tries in order on failure; a `roundrobin` transport exists for distributing volume.
- Per-mailer send when one message must use a specific transport: `Mail::mailer('postmark')->to(...)->send(...)`.

### 5. Queueing Notifications and Mail

```php
// Notifications: implement ShouldQueue — each channel delivery becomes a queue job
final class LeaveRequestDecided extends Notification implements ShouldQueue
{
    use Queueable;

    public $queue = 'notifications';

    public function withDelay(object $notifiable): array
    {
        return ['mail' => now()->addSeconds(10), 'broadcast' => now()];  // per-channel delay
    }
}

// Mailables: ShouldQueue on the class makes send() queue automatically
Mail::to($user)->send(new PayslipIssued($employee, $payslip));   // queued transparently
Mail::to($user)->queue(new MonthlyNewsletter());                  // explicit queue
Mail::to($user)->later(now()->addMinutes(10), new FollowUp());    // delayed
```

Rules:

- **Everything user-facing queues.** An SMTP handshake inside a web request is 300–2,000 ms of user-visible latency and a 500 when the provider hiccups.
- Notifications dispatch jobs per notifiable/channel — 500 employees × mail+database is real queue volume; give notifications their own queue and workers (Phase 12 discipline).
- `afterCommit` applies here too: notify about the leave decision only after the transaction holding the decision commits.
- Queued notification classes are serialized like jobs — models by identifier; the same payload rules apply.

### 6. Notification Preferences Per User — the Enterprise Pattern

Enterprises demand a preferences matrix: which topics, which channels, per user.

```php
Schema::create('notification_preferences', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->string('topic', 50);                 // 'leave_decisions', 'payslip_issued', ...
    $table->string('channel', 20);               // 'mail', 'database', 'broadcast', 'vonage'
    $table->boolean('enabled')->default(true);
    $table->timestamps();
    $table->unique(['user_id', 'topic', 'channel']);
});
```

```php
// User model (or a Preferences service)
public function notificationChannelsFor(string $topic): array
{
    $overrides = $this->notificationPreferences
        ->where('topic', $topic)
        ->pluck('enabled', 'channel');            // ['mail' => false, ...]

    return collect(config("notifications.topics.{$topic}.defaults"))   // ['mail','database']
        ->reject(fn ($channel) => $overrides->get($channel) === false)
        ->merge($overrides->filter()->keys())     // explicitly enabled extras (e.g. sms)
        ->unique()
        ->intersect(config("notifications.topics.{$topic}.allowed"))   // policy ceiling
        ->values()
        ->all();
}
```

```php
// config/notifications.php — product policy, not user whim
return [
    'topics' => [
        'leave_decisions' => [
            'defaults' => ['mail', 'database', 'broadcast'],
            'allowed'  => ['mail', 'database', 'broadcast', 'vonage'],
        ],
        'payslip_issued' => [
            'defaults' => ['mail', 'database'],
            'allowed'  => ['mail', 'database'],
        ],
        'security_alerts' => [
            'defaults' => ['mail', 'database'],
            'allowed'  => ['mail', 'database'],   // NOT disableable — enforce a floor too
        ],
    ],
];
```

`via()` then simply asks the notifiable (as in section 1). Two design points: keep a **non-disableable floor** for compliance topics (security alerts, payslips), and enforce the `allowed` ceiling server-side — the preferences UI is a convenience, not the authority.

### 7. On-Demand Notifications

Recipients who are not (yet) users — a candidate, an external auditor:

```php
Notification::route('mail', 'candidate@example.com')
    ->route('vonage', '+919876543210')
    ->notify(new InterviewScheduled($interview));

// With a display name
Notification::route('mail', ['candidate@example.com' => 'Anita Desai'])
    ->notify(new OfferLetterSent($offer));
```

Database and broadcast channels need a real notifiable; on-demand is for external channels (mail, SMS, Slack webhooks).

### 8. Testing — Notification::fake and Mail::fake

```php
it('notifies the employee on approval through their preferred channels', function () {
    Notification::fake();

    $employee = Employee::factory()->withUser()->create();
    $leave = LeaveRequest::factory()->for($employee)->pending()->create();

    app(ApproveLeaveRequest::class)($leave, $this->manager);

    Notification::assertSentTo($employee->user, LeaveRequestDecided::class,
        function (LeaveRequestDecided $n, array $channels) use ($leave) {
            return $n->leaveRequest->is($leave)
                && $n->decision === 'approved'
                && in_array('database', $channels);
        });

    Notification::assertCount(1);
    Notification::assertNotSentTo($this->manager, LeaveRequestDecided::class);
});

it('renders the payslip mail with the PDF attached', function () {
    Mail::fake();

    IssuePayslips::dispatchSync($this->payrollRun);

    Mail::assertQueued(PayslipIssued::class, fn (PayslipIssued $mail) =>
        $mail->hasTo($this->employee->user->email)
        && $mail->payslip->is($this->payslip));
});

// Content-level test WITHOUT faking — render the mailable directly
it('shows net pay in the payslip email body', function () {
    $mail = new PayslipIssued($this->employee, $this->payslip);

    $rendered = $mail->render();

    expect($rendered)->toContain($this->payslip->net_pay_formatted);
});
```

`fake()` answers "was it sent, to whom, on which channels"; direct `render()` answers "does the email say the right thing". Use both layers; neither sends real mail.

## Real-World Use Cases

| Scenario | Channels & pattern |
|---|---|
| HRMS: leave decision | mail + database + broadcast via preferences; SMS opt-in for field staff without desks |
| Payroll: payslip issued monthly | Mailable with PDF from `hr-documents` disk; database notification linking to the portal copy; NOT disableable |
| ERP: invoice overdue reminders | Notification to the customer contact (on-demand mail), Slack to the collections channel, escalating at 7/14/30 days |
| CRM: deal assigned to rep | database + broadcast for the in-app feed; daily digest mail instead of per-event mail |
| SaaS: security alerts (new device login) | mail + database, floor-enforced; localized templates per user locale |
| Ops: failed payroll sync (Phase 12 `failed()`) | On-demand Slack webhook route to the ops channel |

## Best Practices

| Practice | Why |
|---|---|
| Notifications for fan-out, Mailables for document-grade email | Right tool per job; both queueable |
| Always `ShouldQueue` user-facing sends | Latency and provider failures leave the request path |
| `toDatabase` payload: IDs + display strings | Bell UI renders without refetches; survives model changes |
| Preferences: config defines defaults + allowed; DB stores deviations | Product policy stays in code review; users store only overrides |
| Compliance topics have a non-disableable floor | "I turned off payslip emails" cannot become a legal dispute |
| Attach via `fromStorageDisk`; generate PDFs before mailing | No temp-file juggling; S3-native; retries reuse the artifact |
| Failover mailer + bounce webhooks wired to a suppression list | Deliverability is an operational loop, not a config line |
| Localize with `->locale($user->preferred_locale)` | Multinational tenants read payslips in their language |

## Common Mistakes

**Synchronous sends in the request path**

```php
// ❌ 1.2 s SMTP handshake inside POST /leave-requests/42/approve
Mail::to($user)->send(new LeaveApprovedMail($leave));   // Mailable without ShouldQueue

// ✅ Queue it (ShouldQueue on the class, or ->queue())
Mail::to($user)->queue(new LeaveApprovedMail($leave));
```

**Fat database notification payloads**

```php
// ❌ Whole model serialized into the JSON column — stale immediately, bloats the table
public function toDatabase($n): array { return ['leave' => $this->leaveRequest->toArray()]; }

// ✅ Reference + the display strings the bell needs
public function toDatabase($n): array
{
    return ['leave_request_id' => $this->leaveRequest->id, 'message' => 'Your leave was approved.'];
}
```

**Notifying inside the transaction without afterCommit**

```php
// ❌ Queued mail job may run before commit — mails about a decision that then rolls back
DB::transaction(function () use ($leave, $manager) {
    $leave->approve($manager);
    $leave->employee->user->notify(new LeaveRequestDecided($leave, 'approved'));
});

// ✅ afterCommit on the notification class
public bool $afterCommit = true;
```

**Counting unread the expensive way**

```php
// ❌ Loads every notification into memory to count
$user->notifications->whereNull('read_at')->count();

// ✅ One indexed COUNT, lazily, in shared props
'unreadNotifications' => fn () => $request->user()?->unreadNotifications()->count() ?? 0,
```

**Testing the wrong layer**

```php
// ❌ Notification::fake() then asserting an email body — fake never renders anything
// ✅ fake() for routing/recipients; render() the mailable for content assertions
```

## Performance Considerations

- **Bulk sends are queue floods**: `Notification::send($allEmployees, ...)` for 5,000 users creates thousands of delivery jobs. Use a dedicated queue, chunk dispatch from a job, and rate-limit externally billed channels (SMS).
- **The notifications table grows forever** — index `(notifiable_type, notifiable_id, read_at)` and schedule pruning (delete read > 90 days via a `Prunable` model + `model:prune`).
- **Digest over drip**: 40 CRM events/day per rep = 40 unread emails. Aggregate into a scheduled daily digest topic; store events, mail summaries.
- **Mail rendering cost** (Blade → HTML → CSS inlining) happens in the worker per recipient; for identical bulk content, render once and reuse.
- **SES has a send rate**; keep worker concurrency below it or you trade user-facing errors for throttling exceptions in the queue.
- **Broadcast notifications** share the Reverb pipeline from Lesson 2 — the dedicated-queue advice applies to keep bell latency low.

## Security Considerations

- **Email is plaintext transport with attachments** — a payslip PDF in an inbox is outside your access control forever. Prefer "your payslip is ready" + authenticated portal link; if attaching is required, consider per-policy PDF passwords.
- **Notification content leaks**: push/SMS previews appear on lock screens; keep bodies low-detail ("New leave decision") with detail behind login.
- **On-demand routes come from your data, never request input** — routing mail to a request-supplied address is an open relay for phishing.
- **Database notifications are personal data**: bell endpoints must scope to the authenticated user (the `Notifiable` relation does; custom queries must not forget).
- **Unsubscribe/preference links must be signed URLs** (`URL::signedRoute`) — unauthenticated preference-flipping by guessing IDs is a real attack.
- **Suppression list hygiene**: honoring bounces/complaints is a legal requirement, not just deliverability advice.

## Hands-On Exercises

1. **Multi-channel first notification.** `LeaveRequestDecided` with mail + database; send from the approval action `afterCommit`; verify the `notifications` row and the mail in Mailpit.
2. **The bell.** Shared-prop unread count, notifications index with mark-as-read on visit, "mark all read", and the Echo-driven partial reload. Pest tests for the count logic.
3. **Payslip Mailable.** Markdown template, PDF attached via `fromStorageDisk`, queued, localized subject (`en`/`hi`). Content test via `render()`, routing test via `Mail::fake`.
4. **Preferences matrix.** Schema + `notificationChannelsFor()` + a Vue settings grid (topics × channels, disabled cells for floor/ceiling). Tests: defaults, user disables mail, `security_alerts` cannot be disabled, ceiling blocks SMS on `payslip_issued`.
5. **Failover drill (hard).** Configure `failover` (ses → smtp/Mailpit). Break SES credentials, send 10 payslips, prove fallback delivery from logs. Then wire a fake bounce webhook adding addresses to a suppression table checked before sending.

## Mini Project — HRMS Notification Center

Requirements checklist:

- [ ] Topics: `leave_decisions`, `payslip_issued`, `announcements`, `security_alerts` (floor-enforced)
- [ ] `NotificationPreference` schema + resolver service + Inertia settings grid
- [ ] `LeaveRequestDecided` (notification honoring preferences) and `PayslipIssued` (Mailable with PDF)
- [ ] Bell: unread badge from shared props, dropdown of latest 10, mark-as-read semantics, full index page
- [ ] Real-time badge via broadcast channel; reconnect-safe (server count on reload)
- [ ] Everything queued on `notifications` queue; `afterCommit` on state-change notifications
- [ ] Pruning: read notifications older than 90 days
- [ ] Tests: routing per preferences, floor enforcement, mail content, unread-count behavior

## Enterprise Project Example — Payroll Completion Fan-Out

Month-end (Phase 12 batch) finishes → three audiences, three shapes:

```php
// Runs from the batch's then() callback
final class AnnouncePayrollCompletion implements ShouldQueue
{
    use Queueable;

    public function __construct(public PayrollRun $run) {}

    public function handle(): void
    {
        // 1. Every employee: payslip document mail + bell entry
        $this->run->payslips()->with('employee.user')->chunk(200, function ($payslips) {
            foreach ($payslips as $payslip) {
                Mail::to($payslip->employee->user)
                    ->queue(new PayslipIssued($payslip->employee, $payslip));

                $payslip->employee->user->notify(new PayslipReady($payslip));
            }
        });

        // 2. Finance team: summary notification (database + mail via preferences)
        Notification::send(
            User::role('finance-admin')->where('tenant_id', $this->run->tenant_id)->get(),
            new PayrollRunCompleted($this->run)
        );

        // 3. Ops Slack channel: on-demand route, no user involved
        Notification::route('slack', config('services.slack.payroll_webhook'))
            ->notify(new PayrollRunCompletedOps($this->run));
    }
}
```

Division of labor: heavy per-employee document mail is a **Mailable**; status fan-out is a **notification** honoring preferences; the ops ping is **on-demand**. Each piece is fakeable, retryable, and queue-isolated.

## Interview Questions

1. **Notification vs Mailable — when each?** Notifications model a business message fanned out across channels with per-user routing via `via()`. Mailables model one rich email (layout, attachments) — the document itself. Notifications can even return a Mailable from `toMail`.
2. **How do database notifications work end to end?** The `toDatabase()` array is stored as JSON in the `notifications` table (uuid, type, notifiable morphs, `read_at`). The `Notifiable` trait exposes `notifications`/`unreadNotifications`; marking read sets `read_at`; UIs render from the stored payload.
3. **How would you surface unread counts in an Inertia app?** A lazy closure in `HandleInertiaRequests::share` returning the indexed COUNT — available on every page; pair with a broadcast-triggered partial reload (`router.reload({ only: [...] })`) for real-time updates.
4. **Design per-user notification preferences.** Config declares topics with default and allowed channels; a `(user, topic, channel, enabled)` table stores only deviations; `via()` resolves defaults ± overrides, clamped by the allowed ceiling plus a compliance floor. Enforcement is server-side; the UI is presentation.
5. **What does `ShouldQueue` on a notification actually queue?** The channel delivery jobs, not the `notify()` call — sending to 500 users enqueues many jobs, so queue sizing matters, and `afterCommit` semantics apply as with any job.
6. **Mail failover vs round-robin?** `failover` tries mailers in order when one throws — resilience; `roundrobin` distributes volume. Production standard: failover plus bounce-webhook-driven suppression lists.
7. **`Notification::fake` vs rendering a Mailable — what does each test?** Fake records without delivering: recipients, channels, payload conditions. `render()` produces real HTML for content assertions. Routing tests fake; copy tests render.
8. **Payslip: attachment or link?** Attachments are convenient but leave your security perimeter (forwarding, shared inboxes); a signed/authenticated portal link stays controlled and auditable. Common answer: notification + link by default, attachment as tenant-configurable policy.

## Laravel Documentation References

- https://laravel.com/docs/12.x/notifications
- https://laravel.com/docs/12.x/notifications#database-notifications
- https://laravel.com/docs/12.x/notifications#broadcast-notifications
- https://laravel.com/docs/12.x/notifications#on-demand-notifications
- https://laravel.com/docs/12.x/mail
- https://laravel.com/docs/12.x/mail#markdown-mailables
- https://laravel.com/docs/12.x/mail#attachments
- https://laravel.com/docs/12.x/mocking#notification-fake

## Additional Resources

- Packages: `laravel/slack-notification-channel`, `laravel/vonage-notification-channel`
- Community channels directory — https://laravel-notification-channels.com (FCM, Telegram, Teams, ...)
- Mailpit (local mail catcher) — https://github.com/axllent/mailpit
- AWS SES docs: sandbox exit, DKIM, bounce/complaint SNS handling
- MJML and really-good-emails.com — reference points for email design beyond markdown templates
- Book: "Laravel Queues in Action" — queued notification chapters overlap heavily with this lesson

