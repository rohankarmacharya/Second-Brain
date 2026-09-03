# Understanding `search_path` in PostgreSQL

## Why is it mandatory/recommended to set `search_path = public`? What if we set it to `private`? Or what if we don't set it at all?

`search_path = public` is not universally mandatory for every PostgreSQL function.

It is commonly recommended in Supabase `SECURITY DEFINER` functions because it helps prevent security vulnerabilities.

`search_path` tells PostgreSQL which schemas to search when we use an unqualified object name.

**For example:**

```sql
SELECT * FROM users;
```

With `search_path = public`, PostgreSQL interprets this as:

```sql
SELECT * FROM public.users;
```

---

## Why set it?

Especially with `SECURITY DEFINER`, setting `search_path` explicitly prevents PostgreSQL from resolving an unqualified name to an unexpected or malicious object in another schema.

---

## What if we set it to `private`?

```sql
SET search_path = private;
```

Then `users` resolves to `private.users`.  
There is nothing inherently wrong with that—as long as your objects live in the `private` schema.

---

## What if we don't set it at all?

Imagine our function contains:

```sql
SELECT * FROM users;
```

But PostgreSQL has a session `search_path` like:

```sql
attacker_schema, public
```

PostgreSQL checks schemas in order:
1. `attacker_schema.users`
2. `public.users`

If an attacker managed to create `attacker_schema.users`, PostgreSQL may find that table before our real `public.users`.

- **Our innocent function:** *"Give me `users`."*
- **PostgreSQL:** *"Sure, I found one."* (Meanwhile, it's the attacker's object.)

---

## Why is it especially bad with `SECURITY DEFINER`?

Because the function may be running with elevated privileges (e.g., `postgres` owner permissions).

**The Nightmare Security Combo:**  
`SECURITY DEFINER` → `Uncontrolled search_path` → `Unqualified object names` → **Potential Privilege Escalation / Security Risk**