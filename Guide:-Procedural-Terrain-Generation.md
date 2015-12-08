## Introduction

This page details some of the theory behind the game's implementation of procedural terrain generation. While it should not be necessary to change too much of the inner workings of the terrain generator, it is still helpful to understand it at least on a high level, as otherwise the code may be extremely hard to figure out.

## References

The noise generator that powers the terrain generator came from [this tutorial](http://catlikecoding.com/unity/tutorials/noise/) by CatlikeCoding. A lot of the explanation of the Perlin noise generator is based on that tutorial's excellent overview.

## The noise generator

The terrain generator uses Perlin noise to create its random-looking terrains. [Perlin noise](https://en.wikipedia.org/wiki/Perlin_noise) is a type of multidimensional algorithmically created noise that looks more "fluid" than straightforward random number generation. Briefly summarized, this is achieved by keeping track of not only the _value_ at a given point, but also the _change_ between adjacent points.

> NOTE: Change between adjacent points, you say? Those familiar with control theory might see an analogy here with the P (proportional) part of a PID loop. While I don't know that there's any actual mathematical relation between the two, I think the analogy is helpful, and we will see further parallels later on.

For simplicity's sake, this writeup will cover 2d Perlin noise. The game actually uses 3d noise for more variety, but the same concepts apply.

### Perlin noise in more detail

Like any noise generator, a Perlin noise algorithm actually returns a _value_ corresponding to a _point_ in a coordinate space. This coordinate space need not be the same as the "real" coordinate space that uses the noise - in fact, our game uses separate coordinate spaces for the noise and terrain. The advantage of this is that we can make noise of varying resolutions independently of the true size of the terrain, allowing us to create terrain that is more hilly or less hilly.

### Computing random gradients

The first step of a Perlin noise generator is to compute the change, or gradient, in all directions from the given point. The algorithm considers gradients between each unit step in the coordinate system (e.g. (1,0) to (1,1)), so we first find the closest integer point to the input:
```csharp
int ix0 = Mathf.FloorToInt(point.x);
int iy0 = Mathf.FloorToInt(point.y);
```
And then we find how far we are from it.
```csharp
float posx0 = point.x - ix0;
float posy0 = point.y - iy0;
```
Now, the important thing to note is that gradients are considered to be periodic with each unit step, so the previous value will be 1 unit step away. Thus, we get the following code:
```csharp
float posx1 = posx0 - 1f;
float posy1 = posy0 - 1f;
```
These four coordinates form a unit square, as shown below:
```
(posx1, posy0)-------(posx0, posy0)
       |                    |
       |                    |
       |                    |
       |                    |
       |                    |
       |                    |
(posx1, posy1)-------(posx0, posy1)
```
We now have all the coordinates we need to compute changes. We can now use these to create some random values.

### Correlating points with "random" values

In order for the noise to look convincing, each coordinate needs to be associated with some random value. Perlin noise uses computations to generate values, but these computations still need a starting point that has random-like properties.

At this point, we just want to hardcode a random-like sequence that can form the starting point. Ken Perlin, the inventor of Perlin noise, provides a reference sequence in his publications, and we use the same sequence in our code, encoded as a table named `hash`. It is not reproduced here as it is quite large, but suffice it to say it is random enough to produce interesting noise.

For Perlin noise, we also need basis vectors that define the directions of the different gradients. In order to achieve the fluid look of Perlin noise, a Perlin noise generator must compute gradients in not only the four cardinal directions, but also the diagonals as well. Thus, we get the following basis vectors:
```csharp
private static Vector2[] gradients2D = {
    new Vector2(1f, 0f),
    new Vector2(-1f, 0f),
    new Vector2(0f, 1f),
    new Vector2(0f, -1f),
    new Vector2(1f, 1f).normalized,
    new Vector2(-1f, 1f).normalized,
    new Vector2(1f, -1f).normalized,
    new Vector2(-1f, -1f).normalized
};
private const int gradientsMask2D = 7;
```
The purpose of the `gradientsMask2D` variable is to restrict indices into the table of basis vectors to be valid indices.

We now have all the components we need to start generating random values. First, we use our integer coordinates as indices into the `hash` table, but restricted via modulo to be valid indices. We also generate successor indices, representing the _next_ integer coordinates in the noise space:
```csharp
ix0 &= hashMask;
iy0 &= hashMask;
int ix1 = ix0 + 1;
int iy1 = iy0 + 1;
```
Now we look up the "random" starting values for the left and right edges of our current unit gradient:
```csharp
int hash0 = hash[ix0];
int hash1 = hash[ix1];
```
Now comes the magic. Rather than using these hash values directly as values, we use them to pick four basis vectors from our table of basis vectors, as follows:
```csharp
Vector2 dir00 = gradients2D[hash[hash0 + iy0] & gradientsMask2D];
Vector2 dir01 = gradients2D[hash[hash0 + iy1] & gradientsMask2D];
Vector2 dir10 = gradients2D[hash[hash1 + iy0] & gradientsMask2D];
Vector2 dir11 = gradients2D[hash[hash1 + iy1] & gradientsMask2D];
```
Note that we index by "double hashing" (feeding a hash value back in as an index). In general, for n dimensions, we must do nth-order hashing.

Because of how we chose our basis vectors, the result of the above code is that the change at each corner of our current unit square goes either diagonally or straight left/right/up/down. This is what allows Perlin noise to look more curved and natural than regular noise.

We then compute the gradient values corresponding to the four corners of our unit square, by dotting their coordinates with each of the basis vectors:
```csharp
float val00 = Vector2.Dot(dir00, new Vector2(posx0, posy0));
float val01 = Vector2.Dot(dir01, new Vector2(posx0, posy1));
float val10 = Vector2.Dot(dir10, new Vector2(posx1, posy0));
float val11 = Vector2.Dot(dir11, new Vector2(posx1, posy1));
```

Of course, the value we are really looking for is the value at our input coordinate. Looking back at the unit square diagram, this coordinate is the top-right corner of our unit square. One way to get the value might be to linearly interpolate between the corner values (i.e. assume the change between the corner values is linear, and the compute the value at p using point-slope form). Instead, however, Perlin noise assumes the change between values is polynomial. We can achieve this type of interpolation by passing p into the desired polynomial, and linearly interpolating at the resulting point. Perlin used the following polynomial:
```
f(t) = 6t^5 - 15t^4 + 10t^3
```
We implement this as a function called `smooth`, and pass in the x and y values of our input coordinate:
```csharp
float posx = Smooth(posx0);
float posy = Smooth(posy0);
```
And then we do the interpolation:
```csharp
return Mathf.Lerp(
    Mathf.Lerp(val00, val10, posx),
    Mathf.Lerp(val01, val11, posx),
    posy) * Mathf.Sqrt(2);
```
And that's all there is to Perlin noise!

## Making noise more interesting

In real life, terrains are noisy not just on the large scale, but also on the small scale. A coastline looks jagged overall, but a small part of the coastline also looks jagged. In mathematical terms, we say that terrain is _fractal_ in nature. We can simulate this effect by taking a noise function and recursively applying noise to its output using the same noise function multiple times.

Let's see how this works in the code. In the `sum` function, we first take the random noise sample:
```csharp
float sum = function(point, frequency);
```
Now we want to warp this sample by applying it to itself multiple times. Of course, we don't want to recurse infinitely, so we put an upper limit on how deep we go. This is defined by the `octaves` parameter. For each octave, we descend...
```csharp
for (int i = 1; i < octaves; i++)
{
    ...
```
For best results, we want to make the next layer of noise a little noisier. How much more? We can specify using the `lacunarity` parameter
```csharp
    frequency *= lacunarity;
```
Of course, as we go down each level, we also want to be going smaller and smaller (think Mandelbrot set), so we adjust the noise levels using the `gain` parameter:
```csharp
    amplitude *= gain;
```
And we make the next call the the noise function:
```csharp
    sum += function(point, frequency) * amplitude;
```
Once the loop is done, we can return our fractally-modified sample.

## Applying noise to terrain

We now have our random noise, but we still need to apply it to the terrain. Our terrain uses Unity's built-in terrain engine, which defines the geometry of the terrain using a heightmap. Thus, all we need to do is use our random generator to assign Perlin noise values to each index in the heightmap, and we'll have random terrain! Unfortunately, there is some work that needs to be done in order to get the two systems interacting properly.

First, as previously mentioned, the coordinate spaces of the heightmap and the random noise are not the same. This allows us to vary the dimensions of the random noise without changing the terrain size, allowing us to crate different types of terrain. For instance, applying random noise of small dimension to a fixed-size terrain would result in less hilly terrain than applying random noise of a larger dimension to the same fixed-size terrain. Thus, some coordinate conversion needs to happen.

Second, the heightmap is not indexed by coordinates on the terrain. Rather, it has integer indices corresponding to heightmap positions, and the entire heightmap covers a true size given by heightmapResolution.

The hard work happens in the Refresh function of TerrainCreator.cs. We loop over the terrain and look up random values for each point from our Perlin noise. First, we need to know how far apart consecutive points on the heightmap are. We can compute this step size by taking the inverse of our terrain's heightmap size:
```csharp
float stepSize = 1f / terrain.terrainData.heightmapResolution;
```
Then, for each index `(x,y)` in the heightmap, the corresponding location in the terrain is `(x*stepSize, y*stepSize)`. 

Now we can look up the corresponding position in the noise space. We always normalize our noise coordinates to be of size 1x1, centered at a randomly chosen seed point in order to make terrains look different each time.
```csharp
Vector3 pointLeft = Vector3.Lerp(point00, point01, y * stepSize);
Vector3 pointRight = Vector3.Lerp(point10, point11, y * stepSize);
...
Vector3 point = Vector3.Lerp(pointLeft, pointRight, x * stepSize);
```

Finally, we sample the noise value at the computed point in noise space:
```csharp
float sample = Noise.Sum(noiseFunction, point, frequency, octaves, lacunarity, gain);
```
And use it as the heightmap value at the current index!
```csharp
heights[y, x] = heightRatio * (sample - 1) + 1;
```

The only tricky thing here that we haven't yet talked about is heightRatio. That exists in order to work with the procedures we are about to describe in the next section...

## Making the terrain work with 2d view

Unfortunately, if we stopped there, the terrain would look rather ugly in the 2d view of our game. In the 2d view, we look at the terrain from the side, but since all we've done is deform a flat plane, the terrain does not have any side faces, and we would only be seeing the flat edge of the deformed plane. We can fix this by taking all the points on the edge facing the camera and dropping them down to a very negative height coordinate, thus producing a camera-facing face. 

Unfortunately, due to how Unity's terrain engine works, it's not quite that simple. Recall that our terrain has a _height_ which determines how high we will let our hills and valleys go. Unity terrain also has a parameter called height, which controls the overall height of a terrain object, and - here's the tricky part - any coordinates outside that height range get truncated. Thus, in order to get the effect we want, we need to set the height parameter of the terrain object to some large value, generate the actual noisy terrain at the top of the terrain object (with the desired hill height), and finally move the entire terrain object down until the top (containing the actual terrain) is level with the camera. 

This technique creates a slight complication for our random noise generation. Before, the ground was at 0% of the terrain object's height (the bottom), and a peak was at 100% (the top). Now, the terrain needs to only span the upper "slice" of the very tall terrain object. For instance, if our terrain object has height 1000 and our random terrain has height 60, the terrain only spans 60/1000 = 6% of the terrain object, meaning the ground will be at 94% of the terrain object's height.

To deal with this, we introduce the previously mentioned variable `heightRatio`, defined as the ratio between the desired maximum height and the actual terrain object's height:
```csharp
float heightRatio = height / REAL_HEIGHT;
```
Then, when we generate a random sample (which will be in the range 0 to 1), instead of just taking it and multiplying it by height, we instead do the following transformation:
```csharp
heights[y, x] = heightRatio * (sample - 1) + 1;
```
This operation "squeezes" the height to go from a maximum of 100% to a minimum of 1 - heightRatio, which matches the math in the example we did above.

And with that, we have a randomly generated terrain that looks good in 2d!
