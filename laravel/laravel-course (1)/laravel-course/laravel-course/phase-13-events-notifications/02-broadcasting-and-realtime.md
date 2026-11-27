# Phase 13 · Lesson 2 — Broadcasting & Real-Time with Reverb

> **Phase 13 — Events, Notifications & Mail** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Explain WebSockets vs polling and when real-time is actually worth it
- [ ] Install and run Laravel Reverb locally and in production
- [ ] Distinguish public, private, and presence channels and write channel authorization
- [ ] Broadcast events with `ShouldBroadcast`, shaping payloads via `broadcastOn`/`broadcastWith`
- [ ] Subscribe from Vue 3 with Laravel Echo — components and composables, with cleanup on unmount
- [ ] Use `toOthers()` to avoid echoing a user's own action back at them
- [ ] Build real enterprise features: live dashboards, approval alerts, presence

## Why This Topic Exists

An HR manager keeps the approvals page open; a new leave request arrives; the page still shows yesterday. The workaround era solved this with polling — every open tab asking "anything new?" every few seconds, multiplied by a thousand employees, hammering your database to mostly answer "no". The moment something *does* change, users still wait up to a full poll interval to see it.

Broadcasting flips the direction: the server already knows the exact moment `LeaveRequestSubmitted` fires — it pushes that fact over a persistent WebSocket connection to precisely the browsers that care. Phase 13 Lesson 1 gave us server-side events; broadcasting extends the same events across the wire into Vue. With Reverb, the WebSocket server is first-party Laravel — no third-party service required.

## Theory

### 1. WebSockets vs Polling

```
POLLING — client asks repeatedly                 WEBSOCKET — server pushes once
Browser                    Server                Browser                    Server
   │ GET /approvals?since ──►│  full HTTP cycle     │◄══ persistent connection ══►│
   │◄─── [] (nothing) ───────│  every N sec         │                             │
   │ GET /approvals?since ──►│                      │      (silence — zero cost)  │
   │◄─── [] (nothing) ───────│                      │                             │
   │ GET /approvals?since ──►│   event happens      │      event happens          │
   │◄─── [new request] ──────│   (≤N sec late)      │◄── push {leave_request} ────│ (instant)
```

| Aspect | Polling | WebSockets |
|---|---|---|
| Latency | up to the poll interval | ~instant |
| Idle cost | full request/response × tabs × frequency (auth, boot, queries) | one open socket, near-zero idle |
| Infra | nothing new | socket server (Reverb), scaling story |
| Fit | rarely-changing data, tiny audiences | dashboards, notifications, collaboration |

Honest engineering note: for one admin screen refreshed by three people, polling every 30 s is fine and simpler. Broadcasting earns its infrastructure when latency matters (approvals, attendance boards) or audiences are large (every employee's notification bell).

### 2. Laravel Reverb Setup

```bash
php artisan install:broadcasting     # installs Reverb, config, echo.js scaffold, .env keys
php artisan reverb:start             # dev: ws server on :8080
```

```dotenv
BROADCAST_CONNECTION=reverb

REVERB_APP_ID=hrms
REVERB_APP_KEY=base64:generated-key
REVERB_APP_SECRET=base64:generated-secret
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http

# Vite passes these to Echo in the browser
VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

Moving parts — keep this picture in your head:

```
[PHP app / queue worker] ──(publish event)──► [Reverb :8080] ══ws══► [Browser: Echo]
        ▲                                            ▲
        │                                            │
   queued broadcast job                    private-channel auth callback:
   (broadcasting uses the queue!)          Echo POSTs /broadcasting/auth to YOUR app
```

Production: run `reverb:start` under Supervisor/systemd like a queue worker; terminate TLS at nginx and proxy `/app` (ws path) to Reverb; `REVERB_SCHEME=https`, port 443 on the client side. Since **broadcast events go through the queue**, a stuck queue = "real-time" updates arriving minutes late — monitor both.

### 3. Channels and Authorization

| Channel type | Who may listen | Auth | Use |
|---|---|---|---|
| Public `Channel` | anyone who knows the name | none | truly public data only (status page) |
| `PrivateChannel` | authorized users | callback in `routes/channels.php` | almost everything in an enterprise app |
| `PresenceChannel` | authorized users, membership visible | callback returns member info | who's online, collaborative editing |

```php
// routes/channels.php — authorization callbacks (these ARE your security boundary)
use Illuminate\Support\Facades\Broadcast;

// Personal channel: only the user themself
Broadcast::channel('App.Models.User.{id}', function (User $user, int $id) {
    return $user->id === $id;
});

// Department dashboard: managers of that department, same tenant enforced
Broadcast::channel('tenants.{tenant}.departments.{department}.approvals',
    function (User $user, Tenant $tenant, Department $department) {
        return $user->tenant_id === $tenant->id
            && $user->employee?->managesDepartment($department);
    }
);

// Presence: return member data (truthy = authorized, array = visible member info)
Broadcast::channel('tenants.{tenant}.reviews.{review}.editors',
    function (User $user, Tenant $tenant, PerformanceReview $review) {
        if ($user->tenant_id === $tenant->id && $user->can('edit', $review)) {
            return ['id' => $user->id, 'name' => $user->name, 'avatar' => $user->avatar_url];
        }
        return false;
    }
);
```

Notes: channel wildcards support model binding; the callback runs on **your app** when Echo hits `/broadcasting/auth` with the session cookie — standard auth, standard policies. Always include the tenant in the channel name **and** re-check it in the callback: the name is namespacing, the callback is security.

### 4. Broadcasting Events — ShouldBroadcast, broadcastOn, broadcastWith

```php
final class LeaveRequestSubmitted implements ShouldBroadcast
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    public function __construct(public LeaveRequest $leaveRequest) {}

    // WHERE: one event may target several channels
    public function broadcastOn(): array
    {
        $lr = $this->leaveRequest;
        return [
            new PrivateChannel("tenants.{$lr->tenant_id}.departments.{$lr->employee->department_id}.approvals"),
            new PrivateChannel("App.Models.User.{$lr->employee->manager->user_id}"),
        ];
    }

    // WHAT: explicit wire payload — never dump the model
    public function broadcastWith(): array
    {
        return [
            'id'            => $this->leaveRequest->id,
            'employee_name' => $this->leaveRequest->employee->full_name,
            'type'          => $this->leaveRequest->type->label(),
            'from'          => $this->leaveRequest->starts_on->toDateString(),
            'to'            => $this->leaveRequest->ends_on->toDateString(),
            'days'          => $this->leaveRequest->working_days,
        ];
    }

    public function broadcastAs(): string        // optional stable wire name
    {
        return 'leave-request.submitted';
    }

    public function broadcastQueue(): string     // don't let dashboards wait behind PDFs
    {
        return 'broadcasts';
    }
}
```

- Without `broadcastWith`, Laravel serializes **all public properties** — for a `LeaveRequest` model that means leaking every column (including anything sensitive) to every channel subscriber. Always define the payload explicitly.
- `ShouldBroadcast` queues the broadcast; `ShouldBroadcastNow` skips the queue for latency-critical, cheap events.
- Custom `broadcastAs` names require a leading dot when listening client-side (`.leave-request.submitted`) — a classic gotcha.

### 5. Laravel Echo in Vue 3

`install:broadcasting` scaffolds `resources/js/echo.js` (Echo instance on `window.Echo`). The disciplined way to consume it is a composable that guarantees cleanup:

```js
// resources/js/composables/useChannel.js
import { onMounted, onBeforeUnmount } from 'vue'

export function usePrivateChannel(channelName, events) {
    let channel = null

    onMounted(() => {
        channel = window.Echo.private(channelName)
        for (const [event, handler] of Object.entries(events)) {
            channel.listen(event, handler)
        }
    })

    onBeforeUnmount(() => {
        // CRITICAL: leave on unmount — else zombie handlers stack up across navigation
        window.Echo.leave(channelName)
    })

    return () => channel
}
```

```vue
<!-- resources/js/Pages/Approvals/Index.vue -->
<script setup>
import { ref } from 'vue'
import { usePrivateChannel } from '@/composables/useChannel'

const props = defineProps({ pendingRequests: Array, tenantId: Number, departmentId: Number })
const pending = ref([...props.pendingRequests])

usePrivateChannel(
    `tenants.${props.tenantId}.departments.${props.departmentId}.approvals`,
    {
        '.leave-request.submitted': (payload) => pending.value.unshift(payload),
        '.leave-request.withdrawn': (payload) => {
            pending.value = pending.value.filter(r => r.id !== payload.id)
        },
    }
)
</script>
```

Presence channels in a composable:

```js
// useReviewPresence.js — who is editing this performance review?
import { ref, onMounted, onBeforeUnmount } from 'vue'

export function useReviewPresence(tenantId, reviewId) {
    const editors = ref([])
    const name = `tenants.${tenantId}.reviews.${reviewId}.editors`

    onMounted(() => {
        window.Echo.join(name)
            .here(members => editors.value = members)                    // initial roster
            .joining(member => editors.value.push(member))
            .leaving(member => {
                editors.value = editors.value.filter(m => m.id !== member.id)
            })
            .error(err => console.error('presence auth failed', err))
    })

    onBeforeUnmount(() => window.Echo.leave(name))

    return { editors }
}
```

With Inertia, remember page components unmount on navigation — the composable pattern makes leave/cleanup automatic instead of a per-page chore. For app-wide channels (the notification bell), subscribe once in the persistent layout component, not in pages.

### 6. toOthers() — Don't Echo the Actor

The user who performs an action already updates their own UI optimistically (or via the Inertia response). Broadcasting back to them causes duplicates — the submitted request appears twice in their list:

```php
// Controller
$leave = $request->user()->employee->leaveRequests()->create($validated);

broadcast(new LeaveRequestSubmitted($leave))->toOthers();   // everyone on the channel EXCEPT me
```

Mechanics: Echo attaches its socket ID (`X-Socket-ID` header) to HTTP requests; `toOthers()` tells Reverb to skip that socket. Requires the event to use `InteractsWithSockets` and requests to go through axios/Inertia (which forward the header automatically).

### 7. Real-Time Enterprise Examples

**Live attendance dashboard** — punches stream onto an HR wallboard:

```php
final class AttendancePunchRecorded implements ShouldBroadcast
{
    public function __construct(public AttendancePunch $punch) {}

    public function broadcastOn(): array
    {
        return [new PrivateChannel("tenants.{$this->punch->tenant_id}.attendance-board")];
    }

    public function broadcastWith(): array
    {
        return [
            'employee_id'   => $this->punch->employee_id,
            'employee_name' => $this->punch->employee->full_name,
            'direction'     => $this->punch->direction,        // in / out
            'at'            => $this->punch->punched_at->toIso8601String(),
            'present_count' => $this->punch->tenant->presentEmployeeCount(),  // precomputed, cached
        ];
    }
}
```

**Approval notifications** — the manager's bell rings the moment a request lands (pairs with database notifications in Lesson 3: DB row = durable truth, broadcast = instant delivery).

**Presence in collaborative editing** — the presence composable above shows "Priya is also editing this review", preventing two managers from overwriting each other; combine with a broadcastable `ReviewSectionLocked` event for soft locking.

## Real-World Use Cases

| Scenario | Channel design |
|---|---|
| HR wallboard: who's in the office now | Private `tenants.{t}.attendance-board`; HR-role check in callback |
| Manager approval alerts | Private per-user `App.Models.User.{id}` + department channel for team leads |
| Payroll batch progress bar (Phase 12 tie-in) | Private `tenants.{t}.payroll-runs.{run}`; batch `progress()` broadcasts at 5% steps |
| ERP: warehouse stock ticker on ops screens | Private `tenants.{t}.warehouses.{w}.stock`; throttled aggregate events |
| CRM: deal room with account team presence | Presence `tenants.{t}.deals.{deal}.room`; member info = name + avatar |
| SaaS: tenant-wide maintenance banner | Public `system.announcements` (genuinely public, content-free of tenant data) |

## Best Practices

| Practice | Why |
|---|---|
| Private channels by default; public only for truly public data | Channel auth is your only gate on the wire |
| Tenant ID in channel name AND verified in the auth callback | Name = routing; callback = security — never conflate |
| Always define `broadcastWith` | Default serialization leaks whole models |
| Dedicated `broadcasts` queue (or `ShouldBroadcastNow` for cheap, urgent events) | Real-time behind a 5-min PDF job is not real-time |
| Compose Echo via composables with `onBeforeUnmount` cleanup | SPA navigation without leaks or duplicate handlers |
| `toOthers()` on user-initiated events | Actor's UI already updated; avoid doubles |
| Broadcast deltas or small aggregates, not full lists | Clients patch state; payloads stay tiny |
| Design for missed messages (refetch on reconnect) | Sockets drop; broadcast is delivery, DB is truth |

## Common Mistakes

**Public channels for business data**

```php
// ❌ Anyone can subscribe to 'attendance-board' from the console — payroll-adjacent data leaked
public function broadcastOn(): array { return [new Channel('attendance-board')]; }

// ✅ Private + tenant-scoped + auth callback
public function broadcastOn(): array
{
    return [new PrivateChannel("tenants.{$this->punch->tenant_id}.attendance-board")];
}
```

**Leaking the whole model**

```php
// ❌ No broadcastWith → every public property serialized: salary-relevant fields on the wire
final class EmployeeUpdated implements ShouldBroadcast
{
    public function __construct(public Employee $employee) {}
}

// ✅ Explicit minimal payload
public function broadcastWith(): array
{
    return ['id' => $this->employee->id, 'name' => $this->employee->full_name];
}
```

**Subscribing without cleanup**

```js
// ❌ In a page component: navigate away and back 5 times → 5 duplicate handlers, 5x state updates
onMounted(() => window.Echo.private(name).listen('.x', handler))

// ✅ Symmetric leave
onBeforeUnmount(() => window.Echo.leave(name))
```

**Forgetting the dot with broadcastAs**

```js
// ❌ Listens for App\Events\LeaveRequestSubmitted — never fires (event renamed on the wire)
channel.listen('LeaveRequestSubmitted', handler)

// ✅ Custom broadcastAs names need the leading dot
channel.listen('.leave-request.submitted', handler)
```

**Trusting channel names as security**

```php
// ❌ Callback checks nothing but authentication — any logged-in user of ANY tenant may join
Broadcast::channel('tenants.{tenant}.attendance-board', fn (User $u) => true);

// ✅ Verify membership explicitly
Broadcast::channel('tenants.{tenant}.attendance-board',
    fn (User $u, Tenant $t) => $u->tenant_id === $t->id && $u->can('viewAttendanceBoard', $t));
```

## Performance Considerations

- **Broadcasts ride the queue** (`ShouldBroadcast`): a congested default queue delays "real-time" by minutes. Dedicated `broadcasts` queue with its own fast workers, or `ShouldBroadcastNow` for cheap high-priority pushes.
- **Event volume**: an attendance system with 2,000 punches at 9:00 am = 2,000 broadcasts in minutes. Throttle high-frequency streams: aggregate ("present: 1,412") on a short debounce beats per-punch payloads for wallboards.
- **Payload size**: keep under a few KB; broadcast deltas and let clients patch local state. Full-list payloads × thousand subscribers multiplies bandwidth pointlessly.
- **Auth request storms**: every private-channel subscription hits `/broadcasting/auth`. A page joining 8 channels × 500 concurrent users at deploy-reconnect = 4,000 auth requests. Consolidate channels (one department channel, not one per widget).
- **Reverb capacity**: single process handles thousands of connections; beyond that, scale horizontally with the Redis scaling option (`REVERB_SCALING_ENABLED=true`) so instances share messages via pub/sub.
- **Reconnect refetch**: on `Echo.connector.pusher.connection.bind('reconnected', ...)` refetch page state — missed-while-offline messages are gone; the DB is the source of truth.

## Security Considerations

- **The auth callback is the entire wall.** Treat `routes/channels.php` with the same review rigor as policies. Always: authenticate, verify tenant, verify role/relationship — the tenant ID in the channel name proves nothing by itself.
- **Never broadcast secrets or bulk PII** — subscribers hold the payload in browser memory/devtools. Broadcast references + minimal display data; sensitive detail is fetched over HTTP with full authorization.
- **Presence member info is visible to all members** — return name/avatar, never email/phone/employee ID beyond what the roster UI needs.
- **`REVERB_APP_SECRET` is server-side only**; only the key reaches the browser via `VITE_`. Leaking the secret lets attackers forge server-to-Reverb publishes.
- **TLS mandatory in production** (`wss://`) — corporate networks love middleboxes; plaintext ws is both insecure and often blocked.
- **Rate-limit `/broadcasting/auth`** like any auth endpoint; it is a target for channel-name enumeration probing.

## Hands-On Exercises

1. **First broadcast.** Install Reverb, build a public `system.announcements` channel and an artisan command `announce {message}` that broadcasts to it; display via a toast in the Vue layout. Verify in the browser network tab (ws frames).
2. **Privatize it.** Move announcements to `tenants.{tenant}.announcements` with tenant-membership auth. Prove with two seeded tenants in two browsers that messages do not cross.
3. **Approvals live-list.** Implement `LeaveRequestSubmitted` (explicit `broadcastWith`, department channel), the `usePrivateChannel` composable with cleanup, and `toOthers()` on submit. Demonstrate: two managers see the new row instantly; the submitting employee sees no duplicate.
4. **Presence room.** Build the performance-review editors presence channel + `useReviewPresence`; show avatars of current editors and a join/leave activity log. Kill a browser tab and verify the roster updates.
5. **Failure drill (hard).** Stop Reverb while the app runs. Document exactly what breaks and what silently queues. Bring it back, verify recovery, then write the Supervisor config + nginx location block for a production deployment, and add a `reconnected → refetch` handler to Exercise 3.

## Mini Project — Live Attendance Wallboard

Requirements checklist:

- [ ] `AttendancePunchRecorded` event: private tenant channel, explicit payload (name, direction, time, present_count), `broadcasts` queue
- [ ] Auth callback: tenant membership + `viewAttendanceBoard` permission
- [ ] Wallboard Vue page: present counter, last-10-punches feed, subscribes via composable with cleanup
- [ ] Debounced aggregate: `present_count` cached 5 s so 500 simultaneous punches don't compute 500 counts
- [ ] Reconnect handling: refetch board state on reconnect
- [ ] Seeder + simulation command `attendance:simulate {tenant} {punches-per-minute}` for demos/load checks
- [ ] Feature test: event broadcast assertion (`Event::fake` + `broadcastOn` unit checks); channel auth test hitting `/broadcasting/auth`

## Enterprise Project Example — Payroll Run Progress (ties Phase 12 to the UI)

The Phase 12 payroll batch broadcasts its progress; finance watches a live bar instead of refreshing.

```php
// Broadcast from the batch's progress callback (throttled to 5% steps)
->progress(function (Batch $batch) use ($run) {
    $step = intdiv($batch->progress(), 5) * 5;
    if (Cache::get("payroll-progress:{$run->id}") !== $step) {
        Cache::put("payroll-progress:{$run->id}", $step, 3600);
        broadcast(new PayrollRunProgress($run->tenant_id, $run->id, $step, $batch->failedJobs));
    }
})

final class PayrollRunProgress implements ShouldBroadcastNow   // tiny payload, skip queue lag
{
    public function __construct(
        public int $tenantId,
        public int $runId,
        public int $progress,
        public int $failed,
    ) {}

    public function broadcastOn(): array
    {
        return [new PrivateChannel("tenants.{$this->tenantId}.payroll-runs.{$this->runId}")];
    }

    public function broadcastWith(): array
    {
        return ['run_id' => $this->runId, 'progress' => $this->progress, 'failed' => $this->failed];
    }
}
```

```php
// routes/channels.php — only finance/HR admins of that tenant
Broadcast::channel('tenants.{tenant}.payroll-runs.{run}',
    fn (User $u, Tenant $t, PayrollRun $run) =>
        $u->tenant_id === $t->id
        && $run->tenant_id === $t->id
        && $u->hasAnyRole(['finance-admin', 'hr-admin']));
```

```vue
<script setup>
const props = defineProps({ run: Object, tenantId: Number })
const progress = ref(props.run.progress)
const failed = ref(props.run.failed_count)

usePrivateChannel(`tenants.${props.tenantId}.payroll-runs.${props.run.id}`, {
    'PayrollRunProgress': (e) => { progress.value = e.progress; failed.value = e.failed },
})
</script>
```

Note the layered truth: the batch table (`Bus::findBatch`) remains the durable source; the broadcast is a hint. If the socket drops, a page reload shows correct progress from props.

## Interview Questions

1. **WebSockets vs polling — the real trade-off?** Polling costs full HTTP cycles per interval per tab and adds up-to-interval latency; sockets cost persistent-connection infrastructure but push instantly with near-zero idle cost. Choose by latency requirement and audience size, not fashion.
2. **Walk through what happens when a browser joins a private channel.** Echo opens/reuses the ws connection to Reverb, requests the channel; for private channels it first POSTs `/broadcasting/auth` (session cookie + socket ID + channel name) to the Laravel app; the callback in `routes/channels.php` authorizes; the signed response lets Reverb admit the subscription.
3. **Private vs presence channels?** Both require auth. Presence additionally shares the authorized members' info with every member and emits join/leave events — for rosters and collaboration UI. The callback returns bool (private) vs member-info array (presence).
4. **Why is `broadcastWith` effectively mandatory?** Default behavior serializes all public event properties — typically entire Eloquent models — leaking columns to every subscriber and bloating frames. Explicit payloads are both a security and performance control.
5. **What does `toOthers()` do and what does it require?** Excludes the initiating client's socket from the broadcast, preventing duplicate UI updates for the actor. Requires `InteractsWithSockets` on the event and the `X-Socket-ID` header on the HTTP request (axios/Inertia send it automatically).
6. **`ShouldBroadcast` vs `ShouldBroadcastNow`?** The former dispatches the broadcast as a queued job (resilient, but inherits queue latency); the latter publishes synchronously in-process (instant, but adds latency to the request and no retry). Progress ticks and typing indicators suit Now; most business events suit the queue with a dedicated fast lane.
7. **How do you prevent cross-tenant leakage over WebSockets?** Tenant-prefixed private channels, auth callbacks that verify tenant membership AND resource-tenant match (both bindings), minimal payloads, and tests that assert a user of tenant A receives 403 from `/broadcasting/auth` for tenant B's channels.
8. **A user reports the dashboard stopped updating an hour ago — debugging path?** Check in order: Reverb process up? Queue workers processing the broadcasts queue (queued broadcasts!)? Client reconnected after a network change (reconnect handler/refetch)? Auth failing after session expiry? Each layer fails silently to the end user, so instrument all four.

## Laravel Documentation References

- https://laravel.com/docs/12.x/broadcasting
- https://laravel.com/docs/12.x/reverb
- https://laravel.com/docs/12.x/broadcasting#authorizing-channels
- https://laravel.com/docs/12.x/broadcasting#defining-broadcast-events
- https://laravel.com/docs/12.x/broadcasting#only-to-others
- https://laravel.com/docs/12.x/broadcasting#presence-channels
- https://laravel.com/docs/12.x/broadcasting#client-side-installation

## Additional Resources

- Laravel Echo repository and docs — https://github.com/laravel/echo
- Reverb announcement & deep-dive posts on the Laravel blog
- Pusher protocol docs (the wire protocol Reverb speaks) — useful for debugging frames
- Package: `laravel/echo` + `pusher-js` (client pair for Reverb)
- Article: "Scaling Reverb with Redis" — official docs section on horizontal scaling
- Video: Laracasts "Real-time Laravel with Reverb" series
