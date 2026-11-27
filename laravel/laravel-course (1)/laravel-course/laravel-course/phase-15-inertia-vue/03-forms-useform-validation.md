# Phase 15 · Lesson 3 — Forms, useForm, and Validation

> **Phase 15 — Inertia.js + Vue** · Estimated time: **5 hours**

## Learning Objectives

- [ ] Build forms with `useForm`: data, submit methods, `processing`, `progress`, `errors`, `recentlySuccessful`
- [ ] Explain the full validation cycle: POST → 422-free 302 → error bag → shared errors prop → `form.errors`
- [ ] Use named error bags to isolate multiple forms on one page
- [ ] Upload files inside `useForm` with automatic `FormData` conversion and progress bars
- [ ] Control `preserveState` / `preserveScroll` on submits
- [ ] Add live validation with Laravel Precognition
- [ ] Build a reusable `EmployeeForm` component shared by create and edit pages

## Why This Topic Exists

Forms are 70% of an enterprise back-office. In an API+SPA world every form needs: a request DTO, client validation rules (duplicated), an error-shape convention, loading flags, dirty tracking, file-upload plumbing, and reset logic — per form, forever.

Inertia's `useForm` collapses that. It is a small reactive wrapper that mirrors Laravel's native behavior: submit like a classic HTML form, let the Form Request validate, and if validation fails the errors flow back **automatically** into `form.errors` — no `try/catch`, no error-shape bikeshedding, no duplicated rules. Laravel stays the single source of validation truth, and the client gets first-class UX (spinners, progress, dirty state) for free.

## Theory

### 1. useForm Fundamentals

```vue
<!-- resources/js/Pages/Departments/Create.vue -->
<script setup>
import { useForm, Head, Link } from '@inertiajs/vue3';

const form = useForm({
    name: '',
    code: '',
    manager_id: null,
    is_active: true,
});

const submit = () => form.post(route('departments.store'));
</script>

<template>
    <Head title="New Department" />
    <form @submit.prevent="submit" class="max-w-lg space-y-4">
        <div>
            <label for="name" class="block text-sm font-medium">Name</label>
            <input id="name" v-model="form.name" type="text" class="mt-1 w-full rounded border-gray-300" />
            <p v-if="form.errors.name" class="mt-1 text-sm text-red-600">{{ form.errors.name }}</p>
        </div>

        <div>
            <label for="code" class="block text-sm font-medium">Code</label>
            <input id="code" v-model="form.code" type="text" maxlength="8" class="mt-1 w-full rounded border-gray-300" />
            <p v-if="form.errors.code" class="mt-1 text-sm text-red-600">{{ form.errors.code }}</p>
        </div>

        <label class="flex items-center gap-2">
            <input v-model="form.is_active" type="checkbox" class="rounded" />
            <span>Active</span>
        </label>

        <div class="flex items-center gap-3">
            <button type="submit" :disabled="form.processing"
                class="rounded bg-indigo-600 px-4 py-2 text-white disabled:opacity-50">
                {{ form.processing ? 'Saving…' : 'Save department' }}
            </button>
            <Link :href="route('departments.index')" class="text-gray-600">Cancel</Link>
            <span v-if="form.recentlySuccessful" class="text-sm text-green-600">Saved.</span>
        </div>
    </form>
</template>
```

The form object's API surface:

| Member | Type | Purpose |
| --- | --- | --- |
| `form.<field>` | reactive | Two-way bound field values |
| `form.post/put/patch/delete(url, opts)` | method | Submit with that HTTP verb |
| `form.processing` | boolean | In-flight flag → disable the submit button |
| `form.progress` | object\|null | `{ percentage, loaded, total }` during uploads |
| `form.errors` | object | `{ field: 'First message' }` from the server |
| `form.hasErrors` | boolean | Any error present |
| `form.isDirty` | boolean | Differs from initial data → "unsaved changes" guards |
| `form.recentlySuccessful` | boolean | `true` for 2 s after success → inline "Saved." |
| `form.wasSuccessful` | boolean | Latched success flag |
| `form.reset(...fields)` | method | Restore initial values (all or named fields) |
| `form.defaults()` | method | Re-baseline current values as the new initial state |
| `form.clearErrors(...fields)` | method | Dismiss errors manually |
| `form.transform(cb)` | method | Map data just before sending (not stored) |
| `form.cancel()` | method | Abort the in-flight request |

Server side — a standard Form Request, nothing Inertia-specific:

```php
// app/Http/Requests/StoreDepartmentRequest.php
class StoreDepartmentRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Department::class);
    }

    public function rules(): array
    {
        return [
            'name' => ['required', 'string', 'max:120'],
            'code' => ['required', 'string', 'max:8', 'alpha_num:ascii',
                       Rule::unique('departments')->where('tenant_id', tenant()->id)],
            'manager_id' => ['nullable', Rule::exists('employees', 'id')],
            'is_active' => ['boolean'],
        ];
    }
}
```

```php
// DepartmentController
public function store(StoreDepartmentRequest $request): RedirectResponse
{
    Department::create($request->validated());

    return to_route('departments.index')->with('success', 'Department created.');
}
```

### 2. The Validation Cycle (No JSON, No 422 Handling in Your Code)

```
┌────────┐ 1. form.post('/departments')  ┌──────────────────────────────┐
│  Vue   │ ────────────────────────────► │ StoreDepartmentRequest fails │
│ (XHR)  │                               │ Laravel: redirect()->back()  │
│        │ ◄──────────────────────────── │ ->withErrors($validator)     │
│        │ 2. 302 Location: /departments/create                         │
│        │    (errors flashed to SESSION under an error bag)            │
│        │ 3. client follows redirect (GET, X-Inertia)                  │
│        │ ────────────────────────────► │ Create page re-rendered;     │
│        │ ◄──────────────────────────── │ middleware shares session    │
│        │ 4. page object: props.errors = { code: 'The code has        │
│        │    already been taken.' }     └──────────────────────────────┘
│        │ 5. useForm sees props.errors change → copies into form.errors
└────────┘    form.processing → false; inputs still hold user's values
```

Key implications:

- Validation errors travel through the **session**, exactly like classic Blade `@error` — which is why zero client code is needed.
- The middleware's `resolveValidationErrors` flattens Laravel's per-field arrays to the **first message per field** (`form.errors.code` is a string).
- Because the response is a 302 back to the same page, `preserveState` defaults keep your form component instance (and its typed values) alive.

### 3. Error Bags: Multiple Forms per Page

Two forms on one settings page would overwrite each other's `props.errors`. Named error bags scope them:

```js
// Profile form
const profileForm = useForm({ name: '', email: '' });
profileForm.post(route('settings.profile'), { errorBag: 'profile' });

// Password form on the same page
const passwordForm = useForm({ current_password: '', password: '', password_confirmation: '' });
passwordForm.put(route('settings.password'), { errorBag: 'password' });
```

```php
// Server: validate into the matching bag
$request->validateWithBag('password', [
    'current_password' => ['required', 'current_password'],
    'password' => ['required', Password::defaults(), 'confirmed'],
]);
```

Each `useForm` instance then only receives errors from its own bag — `passwordForm.errors.password` never bleeds into `profileForm.errors`.

### 4. File Uploads: FormData and Progress

When any value is a `File`, `useForm` automatically switches the request to `multipart/form-data`:

```vue
<script setup>
import { useForm } from '@inertiajs/vue3';

const form = useForm({
    title: '',
    document: null,          // File
    visibility: 'private',
});

const onFileChange = (e) => (form.document = e.target.files[0] ?? null);

const submit = () => form.post(route('employees.documents.store', props.employee.id));
</script>

<template>
    <form @submit.prevent="submit" class="space-y-4">
        <input v-model="form.title" type="text" placeholder="Document title" />
        <input type="file" accept=".pdf,.docx" @change="onFileChange" />
        <p v-if="form.errors.document" class="text-sm text-red-600">{{ form.errors.document }}</p>

        <div v-if="form.progress" class="h-2 w-full rounded bg-gray-200">
            <div class="h-2 rounded bg-indigo-600 transition-all"
                :style="{ width: form.progress.percentage + '%' }" />
        </div>

        <button :disabled="form.processing">Upload</button>
    </form>
</template>
```

```php
public function store(StoreDocumentRequest $request, Employee $employee): RedirectResponse
{
    $path = $request->file('document')->store("tenants/".tenant()->id."/employee-docs");

    $employee->documents()->create([
        'title' => $request->validated('title'),
        'path' => $path,
        'visibility' => $request->validated('visibility'),
        'uploaded_by' => $request->user()->id,
    ]);

    return back()->with('success', 'Document uploaded.');
}
```

Caveat: browsers cannot send `multipart/form-data` with a true `PUT`. For updates, POST with method spoofing:

```js
// ❌ form.put(url) with a File silently loses the upload in PHP
// ✅
const form = useForm({ _method: 'put', title: '', document: null });
form.post(route('employees.documents.update', doc.id));  // Laravel treats it as PUT
```

### 5. preserveState and preserveScroll on Submit

```js
form.post(route('employees.store'), {
    preserveScroll: true,          // don't jump to top on the redirect-back
    preserveState: true,           // keep this component instance (default for errors)
    onSuccess: () => form.reset('password'),
    onError: (errors) => firstErrorField(errors)?.focus?.(),
    onFinish: () => (submitting.value = false),
});
```

| Option | Default on submit | Use |
| --- | --- | --- |
| `preserveScroll` | `false` | `true` for forms below the fold, table row actions |
| `preserveState` | `true` on error, page-remount on success navigation | Set `false` to force a fresh component |
| `onBefore/onStart/onProgress/onSuccess/onError/onFinish` | — | Lifecycle hooks; return `false` from `onBefore` to cancel |

### 6. transform: Reshaping Data at Send Time

`transform` runs at submit, without mutating the visible form state — for formatting dates, stripping helper fields, or injecting composed values:

```js
const form = useForm({ starts_at: null, ends_at: null, half_day: false, reason: '' });

form.transform((data) => ({
    ...data,
    starts_at: data.starts_at?.toISOString().slice(0, 10),
    ends_at: data.half_day ? data.starts_at?.toISOString().slice(0, 10)
                           : data.ends_at?.toISOString().slice(0, 10),
})).post(route('leave-requests.store'));
```

### 7. Precognition: Live Validation Without Duplication

Laravel Precognition runs your **real Form Request rules** on blur/change, before submit — no rule duplication:

```php
// routes/web.php
Route::post('/leave-requests', [LeaveRequestController::class, 'store'])
    ->middleware([HandlePrecognitiveRequests::class])
    ->name('leave-requests.store');
```

```vue
<script setup>
import { useForm } from 'laravel-precognition-vue-inertia';

const form = useForm('post', route('leave-requests.store'), {
    type: 'annual',
    starts_at: null,
    ends_at: null,
    reason: '',
});

const submit = () => form.submit({ preserveScroll: true });
</script>

<template>
    <input v-model="form.starts_at" type="date" @change="form.validate('starts_at')" />
    <p v-if="form.invalid('starts_at')" class="text-sm text-red-600">{{ form.errors.starts_at }}</p>

    <textarea v-model="form.reason" @blur="form.validate('reason')" />
    <p v-if="form.invalid('reason')" class="text-sm text-red-600">{{ form.errors.reason }}</p>

    <button :disabled="form.processing || form.hasErrors">Request leave</button>
</template>
```

A Precognition request sends the `Precognition: true` header; Laravel runs **only** the validation (controller body never executes) and returns the outcome. Debouncing is built in. Business-rule checks that must not run precognitively can be guarded with `$request->isPrecognitive()` inside `withValidator`.

### 8. Reusable EmployeeForm (Create + Edit)

```vue
<!-- resources/js/Components/Employees/EmployeeForm.vue -->
<script setup>
import { useForm } from '@inertiajs/vue3';
import FormField from '@/Components/FormField.vue';

const props = defineProps({
    employee: { type: Object, default: null },   // null → create mode
    departments: { type: Array, required: true },
});

const isEdit = !!props.employee;

const form = useForm({
    first_name: props.employee?.first_name ?? '',
    last_name: props.employee?.last_name ?? '',
    email: props.employee?.email ?? '',
    job_title: props.employee?.job_title ?? '',
    department_id: props.employee?.department_id ?? null,
    hired_at: props.employee?.hired_at ?? '',
});

const submit = () => {
    const options = { preserveScroll: true };
    isEdit
        ? form.put(route('employees.update', props.employee.id), options)
        : form.post(route('employees.store'), options);
};
</script>

<template>
    <form @submit.prevent="submit" class="grid max-w-2xl grid-cols-2 gap-4">
        <FormField label="First name" :error="form.errors.first_name">
            <input v-model="form.first_name" type="text" />
        </FormField>
        <FormField label="Last name" :error="form.errors.last_name">
            <input v-model="form.last_name" type="text" />
        </FormField>
        <FormField label="Email" :error="form.errors.email" class="col-span-2">
            <input v-model="form.email" type="email" />
        </FormField>
        <FormField label="Job title" :error="form.errors.job_title">
            <input v-model="form.job_title" type="text" />
        </FormField>
        <FormField label="Department" :error="form.errors.department_id">
            <select v-model="form.department_id">
                <option :value="null" disabled>Select…</option>
                <option v-for="d in departments" :key="d.id" :value="d.id">{{ d.name }}</option>
            </select>
        </FormField>
        <FormField label="Hire date" :error="form.errors.hired_at">
            <input v-model="form.hired_at" type="date" />
        </FormField>

        <div class="col-span-2 flex items-center gap-3">
            <button :disabled="form.processing" class="btn-primary">
                {{ isEdit ? 'Update employee' : 'Create employee' }}
            </button>
            <span v-if="form.isDirty" class="text-sm text-amber-600">Unsaved changes</span>
        </div>
    </form>
</template>
```

Pages become one-liners: `Create.vue` renders `<EmployeeForm :departments="departments" />`; `Edit.vue` renders `<EmployeeForm :employee="employee" :departments="departments" />`. One component, one contract, two routes.

## Real-World Use Cases

- **HRMS**: leave request form with Precognition (overlap checks fire on date blur, before submit); employee document upload with progress bar for 20 MB scans.
- **ERP**: purchase order lines edited in a dirty-tracked form; `form.isDirty` powers "You have unsaved changes" navigation guards on long PO screens.
- **CRM**: contact profile page with three independent forms (details / tags / GDPR consents), each on its own error bag so a consent error never highlights the name field.
- **SaaS settings**: tenant branding form uploading a logo (`_method: 'put'` spoof), workspace rename with `recentlySuccessful` inline confirmation instead of a toast.

## Best Practices

| Practice | Why |
| --- | --- |
| One Form Request per action (`StoreEmployeeRequest`, `UpdateEmployeeRequest`) | Rules diverge (unique-except-self on update); keeps `authorize()` close to the data |
| Always render a per-field error slot | Every field can fail; silent failures burn users |
| Disable submit on `form.processing` | Prevents double-submits creating duplicate invoices |
| Use `form.isDirty` + navigation guard on big forms | ERP users lose 20-minute edits without it |
| Prefer `back()` for validation-adjacent redirects, named routes for success | Mirrors Laravel conventions; predictable history |
| `preserveScroll: true` on any form below the fold | The 302 round-trip otherwise scrolls to top |
| Use `_method` spoofing for uploads on update | PHP cannot parse multipart PUT bodies |
| Keep `transform()` pure and stateless | It runs on every retry; side effects double-fire |
| Test with `assertSessionHasErrors` and `assertInertia` | Both halves of the cycle covered |

## Common Mistakes

**Handling validation like an API client.**

```js
// ❌ Inertia never surfaces a 422 to you; this code path is dead
try {
    await form.post('/employees');
} catch (e) {
    errors.value = e.response.data.errors;
}

// ✅ Errors arrive reactively; just render form.errors
form.post(route('employees.store'), { preserveScroll: true });
```

**Uploading a file with `form.put`.**

```js
// ❌ multipart + PUT: PHP receives an empty body; validation says "document required"
form.put(route('documents.update', doc.id));

// ✅ POST + spoofed method
const form = useForm({ _method: 'put', title: doc.title, document: null });
form.post(route('documents.update', doc.id));
```

**Forgetting `form.reset()` on password fields after failure.**

```js
// ❌ Server rejected the password; the wrong value silently stays bound
form.post(route('settings.password'), { errorBag: 'password' });

// ✅ Clear sensitive fields whatever the outcome
form.post(route('settings.password'), {
    errorBag: 'password',
    onError: () => form.reset('password', 'password_confirmation'),
    onSuccess: () => form.reset(),
});
```

**Mutating form data inside `transform`.**

```js
// ❌ transform must return new data, not mutate bound state
form.transform((data) => { data.code = data.code.toUpperCase(); return data; });

// ✅ Return a mapped copy; the inputs keep what the user typed
form.transform((data) => ({ ...data, code: data.code.toUpperCase() }));
```

## Performance Considerations

- **A failed validation costs two requests** (POST → 302 → GET of the same page). Keep that GET cheap: heavy props on form pages should be `defer()`/`optional()` or cached, or the user pays the dashboard price per typo.
- **Precognition adds requests by design** — debounce is built in, but validate on `blur`/`change`, not on every keystroke, and only for fields with expensive rules (unique checks).
- **Large uploads**: raise `upload_max_filesize`/`post_max_size` in PHP and body size in nginx; chunk very large files outside `useForm` (e.g. resumable uploads to S3 with a signed URL, then submit the path).
- **`form.progress` re-renders per event** — keep progress-bar markup tiny; don't recompute expensive derived state from it.
- **Dropdown data for form pages** (departments, managers) is highly cacheable per tenant — `Cache::remember` for an hour beats a query per validation round-trip.

## Security Considerations

- **`authorize()` in the Form Request is the enforcement point** — the create button being hidden client-side means nothing. Every store/update/delete must pass a policy.
- **Validate files strictly**: `['required', File::types(['pdf', 'docx'])->max(10 * 1024)]`; never trust the client's MIME or extension; store outside the public disk; serve via signed, policy-checked download routes.
- **Mass assignment**: pair `$request->validated()` with `$fillable` — never `$request->all()` into `create()`. Fields absent from `rules()` never reach the model.
- **Unique rules must be tenant-scoped** in multi-tenant apps (`Rule::unique(...)->where('tenant_id', ...)`) or validation leaks the existence of other tenants' codes/emails.
- **Precognition runs your rules but not your controller** — but `authorize()` still runs; keep it accurate or precognitive requests probe authorization gaps.
- **Error messages leak data**: "email already taken" is a user-enumeration primitive on public forms; use deliberately vague messages there. Internal admin forms may keep precise messages.

## Hands-On Exercises

1. **Anatomy tour (easy).** Build the department create form above, then in DevTools capture the failed-validation sequence (POST 302, follow-up GET, page object `props.errors`). Annotate each step in a comment block.
2. **Two forms, two bags (easy).** Build a settings page with profile and password forms using `errorBag`. Prove that failing one leaves the other's errors empty.
3. **Upload with progress (medium).** Employee document upload: PDF/DOCX only, 10 MB max, progress bar, list refresh on success (`only: ['documents']`), delete with confirmation. Include the `_method: 'put'` variant for replacing a document.
4. **Precognition (medium).** Convert the leave request form to `laravel-precognition-vue-inertia`: overlap-with-existing-leave rule validates on date change; submit stays disabled while validating or invalid.
5. **Full reuse (hard).** Build the `EmployeeForm` component with a `FormField` wrapper, dirty-state navigation guard (`router.on('before', ...)` returning `confirm()` when `form.isDirty`), and feature tests for both create and edit paths asserting session errors and DB state.

## Mini Project

**Leave Request Workflow Form**

Requirements:

- [ ] `LeaveRequest` model: employee_id, type (enum: annual/sick/unpaid), starts_at, ends_at, half_day, reason, attachment_path, status
- [ ] `StoreLeaveRequestRequest`: dates required, `ends_at >= starts_at`, reason min 20 chars for unpaid type (conditional rule), attachment optional PDF ≤ 5 MB
- [ ] Custom rule `NoOverlappingLeave` querying existing approved requests
- [ ] Vue form with `useForm`: date pickers, conditional reason field, file input with progress bar
- [ ] `transform()` converts Date objects to `Y-m-d` and drops the `half_day` helper when false
- [ ] Precognition live validation on both date fields
- [ ] `preserveScroll` on submit; `recentlySuccessful` inline confirmation; reset after success
- [ ] Feature tests: happy path, overlap rejection, oversized file rejection, unauthorized user (403)

## Enterprise Project Example

Invoice entry in an ERP — a header + line-items form, the hardest common form shape:

```php
class StoreInvoiceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Invoice::class);
    }

    public function rules(): array
    {
        return [
            'customer_id' => ['required', Rule::exists('customers', 'id')
                ->where('tenant_id', tenant()->id)],
            'issued_at' => ['required', 'date'],
            'due_at' => ['required', 'date', 'after_or_equal:issued_at'],
            'lines' => ['required', 'array', 'min:1', 'max:100'],
            'lines.*.description' => ['required', 'string', 'max:255'],
            'lines.*.quantity' => ['required', 'numeric', 'min:0.01'],
            'lines.*.unit_price' => ['required', 'numeric', 'min:0'],
            'lines.*.tax_rate' => ['required', Rule::in([0, 5, 12, 18, 28])],
        ];
    }
}
```

```js
// Nested array errors arrive keyed by dotted path:
// form.errors['lines.2.unit_price'] → "The unit price must be at least 0."
const lineError = (index, field) => form.errors['lines.' + index + '.' + field];

const addLine = () => form.lines.push({ description: '', quantity: 1, unit_price: 0, tax_rate: 18 });
const removeLine = (i) => form.lines.splice(i, 1);
```

The controller wraps creation in a transaction (header + lines + totals) and returns `to_route('invoices.show', $invoice)`. Dotted error keys map 1:1 onto the `v-for` rows — the entire multi-row validation UX costs one helper function.

## Interview Questions

1. **How do validation errors reach `form.errors` without any client error handling?**
   Failed validation redirects back (302) with errors flashed to the session. The Inertia middleware shares session errors into the page object's `errors` prop on the follow-up GET; `useForm` watches that prop and copies messages into `form.errors`.
2. **Why does Inertia use a 302 instead of returning 422 JSON?**
   The protocol mirrors classic browser form semantics so Laravel's `back()->withErrors()` machinery works unchanged, history stays correct, and successful submits are indistinguishable from normal navigation.
3. **When do you need error bags?**
   Multiple independent forms rendered by one page component — each form submits with `errorBag: 'name'` and the server validates with `validateWithBag`, so errors route to the right form only.
4. **How does `useForm` handle file uploads, and what is the PUT caveat?**
   Any `File` value switches the request to `multipart/form-data` automatically and populates `form.progress`. PHP cannot parse multipart PUT bodies, so updates must POST with `_method: 'put'` spoofing.
5. **`transform()` vs computing values in `submit()` — why does transform exist?**
   It maps data at send time without touching bound state, so inputs keep user-friendly values (Date objects, helper flags) while the wire format matches server expectations. It also composes with retries and Precognition.
6. **What is Precognition and what does the server skip?**
   A middleware-driven mode where a request marked `Precognition: true` executes route middleware plus the Form Request's authorization and validation, then returns the outcome without running the controller. The client library validates fields on blur/change against the real rules.
7. **What do `preserveState` and `preserveScroll` do on form submits?**
   `preserveState` keeps the current component instance (retaining unsaved input) when the visit re-renders the same component — the default on validation errors. `preserveScroll` keeps the scroll position through the redirect round-trip instead of jumping to top.
8. **How do you validate an array of line items and show per-row errors?**
   Use `lines.*.field` rules server-side; errors come back keyed as `lines.2.unit_price`, and a small helper binds `form.errors['lines.' + i + '.' + field]` to each row.

## Laravel Documentation References

- https://laravel.com/docs/12.x/validation — Form Requests, error bags, array rules
- https://laravel.com/docs/12.x/precognition — live validation with Vue + Inertia
- https://laravel.com/docs/12.x/filesystem — storing uploads, signed URLs
- https://laravel.com/docs/12.x/authorization — policies behind `authorize()`
- https://inertiajs.com/forms — `useForm` complete reference
- https://inertiajs.com/validation — the error cycle and error bags
- https://inertiajs.com/file-uploads — FormData conversion and method spoofing
- https://inertiajs.com/events — visit lifecycle hooks used by forms

## Additional Resources

- **Package**: `laravel-precognition-vue-inertia` — official Precognition client
- **Package**: `spatie/laravel-data` — typed DTOs that can generate validation rules
- **Package**: `vueuse/core` — `onBeforeUnload` helpers for dirty-form guards
- **Article**: Inertia docs' validation chapter — the definitive mental model for the error cycle
- **Video**: Laracasts — "Build Modern Laravel Apps Using Inertia.js", forms episodes
- **Reference**: OWASP File Upload Cheat Sheet — hardening the document-upload exercise
