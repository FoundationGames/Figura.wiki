Figura adds a special Vector data type for optimizing vector math and keeping it clean.

# Create a Vector: **`vectors.of({x, y, z, w, t, h})`**
Creates a new Vector value from the values passed in the table.
The table passed into this function can be anywhere from 0 (`{}`) to 6 (`{a, b, c, d, e, f}`) values in length.
If your vector was created with a size smaller than 6, you can still get all values 1-6, those you did not specify will default to 0.

# Get Vector Values: **`vector.<value>` or `vector[ <value number> ]`**
You can get each value of a vector either by name or by number.
Let's assume you created a vector variable, simply named `vector`.

To get a value by name, use `vector.<value>`. For example, `vector.x`.
To get a value by number, use `vector[ <value number> ]`, For example, `vector[1]`.

Vectors hold up to 6 values, but each value goes by many different names.
Here you can see the names of each value in the vector.

Value #`1`: `x`, `r`, `u`, `pitch`
Value #`2`: `y`, `g`, `v`, `yaw`, `volume`
Value #`3`: `z`, `b`, `roll`
Value #`4`: `w`, `a`
Value #`5`: `t`
Value #`6`: `h`