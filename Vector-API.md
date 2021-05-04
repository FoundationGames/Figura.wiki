Figura adds a special Vector data type for optimizing vector math and keeping it clean.

# Create a Vector: **`vectors.of({x, y, z, w, t, h})`**
Creates a new Vector value from the values passed in the table. <br/>
The table passed into this function can be anywhere from 0 (`{}`) to 6 (`{a, b, c, d, e, f}`) values in length. <br/>
If your vector was created with a size smaller than 6, you can still get all values 1-6, those you did not specify will default to 0. <br/>

# Getting Vector Values
You can get each value of a vector either by name or by number. <br/>
Let's assume you created a vector variable, simply named `vector`. 

To get a value by name, use `vector.<value>`. For example, `vector.x`. <br/>
To get a value by number, use `vector[ <value number> ]`, For example, `vector[1]`. 

Vectors hold up to 6 values, but each value goes by many different names. <br/>
Here you can see the names of each value in the vector. 

Value #`1`: - `x`, `r`, `u`, `pitch` <br/>
Value #`2`: - `y`, `g`, `v`, `yaw`, `volume` <br/>
Value #`3`: - `z`, `b`, `roll` <br/>
Value #`4`: - `w`, `a` <br/>
Value #`5`: - `t` <br/>
Value #`6`: - `h` 

# Basic Vector Arithmetic
You can add, subtract, multiply, and divide vectors with the basic lua operators.

Assume we have defined two vectors, named `vecA` and `vecB`.

Example of adding: `vecA + vecB` <br/>
Example of subtracting: `vecA - vecB` <br/>
Example of multiplying: `vecA * vecB` <br/>
Example of dividing: `vecA / vecB`

# `vector.getLength() : number`
Gets the length, or magnitude, of the vector. <br/>

The length or magnitude of the vector can be thought of as such: <br/>
Imagine the values in the vector are coordinates. The length of your vector would be the distance from the origin (0, 0, 0, ...) to your vector's coordinates.

***This function DOES NOT RETURN THE NUMBER OF VALUES IN THE VECTOR. That will always be 6 to you as the programmer.***