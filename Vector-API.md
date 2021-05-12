Figura adds a special Vector data type for optimizing vector math and keeping it clean.

## Tutorials:
This page may seem a bit daunting, but each entry will also contain a tutorial to intuitively introduce you to using this fancy API. <br/>
Complete each tutorial in order, with a new blank avatar with an empty model and a new script.

# Create a Vector: **`vectors.of({x, y, z, w, t, h})`**
Creates a new Vector value from the values passed in the table. <br/>
The table passed into this function can be anywhere from 0 (`{}`) to 6 (`{a, b, c, d, e, f}`) values in length. <br/>
If your vector was created with a size smaller than 6, you can still get all values 1-6, those you did not specify will default to 0. <br/>

### Tutorial 1
Start with your empty script file. It should look like this.
```lua
function tick()
end

function render(delta)
end
```
Create a vector variable and `log()` it every tick.
```lua
myVector = vectors.of({1, 2, 3})

function tick()
    log(myVector)
end

function render(delta)
end
```
This code should log `vector: x=1.000000, y=2.000000, z=3.000000, w=0.00000, t=0.00000, h=0.00000` repeatedly in chat.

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

### Tutorial 2
Define your vector *inside* the `tick()` function instead of above it. <br/>
This is so that instead of creating it once when the script starts, it will be re-created each tick.
```lua
function tick()
    myVector = vectors.of({1, 2, 3})
    log(myVector)
end

function render(delta)
end
```
Instead of creating a new vector, get the player's position instead. The player's position is also a vector. <br/>
Since we are re-creating the vector each tick now, its value will always be the player's current position. <br/>
Change the `log()` statement to log `myVector.x` instead of just `myVector`.
```lua
function tick()
    myVector = player.getPos()
    log(myVector.x)
end

function render(delta)
end
```
This code will repeatedly print the player's **x** position in chat. Notice how the number changes as you move. <br/>
Try this: Replace the `x` in `myVector.x` with a different value name (see above this tutorial for all names), and see what gets logged to chat.

# Basic Vector Arithmetic
You can add, subtract, multiply, and divide vectors with the basic lua operators.

Assume we have defined two vectors, named `vecA` and `vecB`.

Example of adding: `vecA + vecB` <br/>
Example of subtracting: `vecA - vecB` <br/>
Example of multiplying: `vecA * vecB` <br/>
Example of dividing: `vecA / vecB`

### Tutorial 3
Let's keep track of the player's location. <br/>
Store the player's position when the script starts in a vector variable at the top of the script.
```lua
playerStartPos = player.getPos()

function tick()
end

function render(delta)
end
```
To get the difference between the player's start position and their current position, subtract the two positions. <br/>
You can log this vector variable.
```lua
playerStartPos = player.getPos()

function tick()
    positionDifference = playerStartPos - player.getPos()
    log(positionDifference)
end

function render(delta)
end
```

# `vector.getLength() : number`
Gets the length, or magnitude, of the vector. <br/>

The length or magnitude of the vector can be thought of as such: <br/>
Imagine the values in the vector are coordinates. The length of your vector would be the distance from the origin (0, 0, 0, ...) to your vector's coordinates.

***This function DOES NOT RETURN THE NUMBER OF VALUES IN THE VECTOR.***

### Tutorial 4
Use the previous tutorial's code, however instead of simply logging the vector itself, log the length of the vector.
This will effectively give you the distance between the starting position and the player's current position.
```lua
playerStartPos = player.getPos()

function tick()
    positionDifference = playerStartPos - player.getPos()
    log(positionDifference.getLength())
end

function render(delta)
end
```