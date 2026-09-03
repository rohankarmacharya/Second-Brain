# FUNCTION vs. PROCEDURE in PostgreSQL

- **Function**: Calculates/returns something.
- **Procedure**: Performs an action.

---

## I. Function

A PostgreSQL function is something we call to get a result.

**Example:**

```sql
CREATE FUNCTION add_numbers(a INT, b INT)
RETURNS INT
AS $$
BEGIN
    RETURN a + b;
END;
$$ LANGUAGE plpgsql;
```

We call it with:

```sql
SELECT add_numbers(3, 9);
```

**Result:** `12`

**Summary:** `SELECT function()` → returns something.

Functions can return:
- Single value
- Multiple values
- Rows
- Tables, etc.

That's why we see functions everywhere in Supabase RPC:

```javascript
supabase.rpc('get_user_assessment')
```

Supabase's `rpc()` calls a PostgreSQL function.

---

## II. Procedure

A procedure is primarily for doing something rather than returning a value.

**Example:**

```sql
CREATE PROCEDURE delete_old_logs()
LANGUAGE plpgsql
AS $$
BEGIN
    DELETE FROM logs WHERE created_at < NOW() - INTERVAL '1 year';
END;
$$;
```

We call it using:

```sql
CALL delete_old_logs();
```

### Key Difference

```sql
SELECT add_numbers(3, 9);   -- Function
CALL delete_old_logs();     -- Procedure
```

---

## What About UPDATE?

`UPDATE` is neither a function nor a procedure; it's a SQL statement. `UPDATE` modifies rows directly.

### 1. Plain UPDATE Statement

```sql
UPDATE users 
SET first_name = 'Rohan' 
WHERE id = 1;
```

This directly changes the table.

### 2. Function Using UPDATE

```sql
CREATE FUNCTION rename_user(uid INT, new_name TEXT)
RETURNS VOID AS $$
BEGIN
    UPDATE users
    SET first_name = new_name
    WHERE id = uid;
END;
$$ LANGUAGE plpgsql;
```

Called with:

```sql
SELECT rename_user(1, 'Rohan');
```

### 3. Procedure Using UPDATE

```sql
CREATE PROCEDURE deactivate_user(uid INT)
LANGUAGE plpgsql AS $$
BEGIN
    UPDATE users
    SET active = false
    WHERE id = uid;
END;
$$;
```

Called with:

```sql
CALL deactivate_user(1);
```