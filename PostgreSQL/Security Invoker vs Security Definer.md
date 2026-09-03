# Security Invoker vs. Security Definer

- **Security Invoker**: Runs with the caller's permissions.
- **Security Definer**: Runs with the function owner's permissions.

---

## a. Security Invoker

Imagine we create:

```sql
CREATE FUNCTION get_user_data()
RETURNS ...
SECURITY INVOKER;
```

User A calls it.

**Postgres:** *"User A is calling this. I'll execute the function using user A's permissions."*

**Execution Flow:**  
`User` → `Function` → `uses user's permissions` → `RLS / privileges apply to user`

> [!NOTE]
> This is generally the safer/default behavior when we don't need elevated privileges.

---

## b. Security Definer

Now:

```sql
CREATE FUNCTION get_user_data()
RETURNS ...
SECURITY DEFINER;
```

Suppose the function is owned by `postgres`.

User A calls it.

**Postgres:** *"This function belongs to postgres, so I'll execute it using postgres's permissions."*

**Execution Flow:**  
`User` → `Function` → `uses function owner's permissions` → `may bypass restrictions the user normally has`

> [!WARNING]
> This is powerful and therefore dangerous if implemented carelessly.

---

## Practical Example

Imagine: `profiles` has RLS where users can only `SELECT` their own profile.

We create:

```sql
CREATE FUNCTION get_all_profiles()
RETURNS SETOF profiles
SECURITY DEFINER
...
```

If the function owner can access all profiles, a normal authenticated user might be able to call:

```sql
SELECT * FROM get_all_profiles();
```

and get everyone's profiles, even though `SELECT * FROM profiles;` would only return their own profile.

That's the power of `SECURITY DEFINER`.

---

## Why Security Definer Can Be Dangerous

Consider:

```sql
CREATE FUNCTION get_data(input TEXT)
RETURNS ...
SECURITY DEFINER
```

If we dynamically construct SQL from input without proper protection, you've created a potentially privileged SQL injection path.

The attacker isn't merely getting their own permissions. They're potentially getting **the function owner's permissions**. That's a much bigger deal.