# Dollar Quoting (`$$`) in PostgreSQL

## We are using `$$` quite a lot, what does it actually mean?

`$$` is a delimiter for a block of SQL code.

**For example:**

```sql
CREATE FUNCTION add_numbers(a INT, b INT)
RETURNS INT
AS $$
BEGIN
    RETURN a + b;
END;
$$ LANGUAGE plpgsql;
```

Here, everything between the two `$$` is the function body.

---

## Why do we need it?

Because the function itself contains SQL/PL/pgSQL statements:

```sql
BEGIN
    RETURN a + b;
END;
```

PostgreSQL needs to know: *"Where does the function's code start and where does it end?"*

`$$` gives it those boundaries:
- `AS` → Here's the function body.
- `$$` → Here's the complete body boundaries.

---

## Why not use `'...'`?

We can use a quoted string, but it gets ugly quickly.

**Imagine:**

```sql
CREATE FUNCTION test()
RETURNS TEXT
AS '
BEGIN
    RETURN ''Hello'';
END;
'
LANGUAGE plpgsql;
```

Notice the doubled single quotes: `''Hello'';`

---

## Named Dollar Delimiters

We can actually name the delimiter — this is a cool PostgreSQL feature.

Instead of:

```sql
$$
...
$$
```

We can use:

```sql
$function$
...
$function$
```

