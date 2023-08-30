# This page should be for documenting patterns in C that resemble patterns in jq

C is not jq.  A lot of jq patterns can't be replicated in C with the `jv` API, but some resemblance for some patterns can be had.

# Array construction

## `[]`

```C
    jv a = jv_array();
```

## `[<literals>]`

```C
    jv a = JV_ARRAY(jv_string("this"),jv_number(3) /*, etc., up to 9 */);
```

## `a |= . + [stuff]`

```C
    jv a = ...; // some array
    jv b = ...; // stuff
    a = jv_array_concat(a, b); // note: frees `b`
```

## Append an element to an array

There's no nice jq equivalent of this, oddly:

```C
    a = jv_array_append(a, v);
```

# Object construction

# Assignments