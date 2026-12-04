---
description: Scaffold a defensive Laravel endpoint (Form Request + thin Controller + Service) following this repo's house rules
argument-hint: <feature description, e.g. "submit exercise and grade via Judge0">
allowed-tools: Read, Grep, Glob, Edit, Write
---

Build an endpoint for: $ARGUMENTS

Follow [.agents/backend.md](../../.agents/backend.md) strictly. Produce, in this order:

1. **Validation** — inline `$request->validate()` for simple rules; a **Form Request** in
   `app/Http/Requests/` when rules are complex, reused, or need authorization.
2. **Thin Controller method** — validate, call the Service, return the response. NO business
   logic in the controller. Catch the Service's domain exceptions here and turn them into the
   user-facing response (log what you catch).
3. **Service method** in `app/Services/` — all logic here, with the two failure paths from
   backend.md:
   - External call / IO / parse failure (Gemini, Judge0, `json_decode`): mirror
     `app/Services/Judge0Service.php` — `catch (\Throwable $e)`, then
     `Log::error('<domain>.<action>.failed', ['action'=>..., 'input'=>..., 'error'=>$e->getMessage()])`
     and return `['success' => false, ...]`. Never log secrets.
   - Domain rule violated (not enough points, out of stock): `throw` — do not wrap it into
     `success => false`. Mirror the `assert*` methods in `RewardPurchaseService`.
   - If it calls an external API (Gemini/Judge0), degrade gracefully when the key is missing.
4. **Route** in the matching role group — `routes/student.php` (`role:student`) or
   `routes/admin.php` (`role:administrator`); shared authenticated routes go in `routes/web.php`.

Before writing, read one existing Service + Controller pair to match naming and
style. After writing, list the files changed and the test command to verify.
