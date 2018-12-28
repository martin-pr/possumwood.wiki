Apart from [rendering existing images loaded from a file](Images-Loading-and-Display), Possumwood can also generate images from scratch and edit existing images using per-pixel expressions. In this tutorial, we explore a very simple setup, which uses [ExprTk](https://github.com/ArashPartow/exprtk) expressions to edit pixels of a generated image.

## Initial setup

To avoid setting up the rendering of a texture in the viewport, we will start with the result of the [image loading tutorial](Images-Loading-and-Display), which can be instantiated from the `image/load` toolbar:

![alt text](image/expressions/initial_setup.png "Initial setup")


Instead of loading an image from a file, we will create a new image object using the `images/generate` node. To make the result visible in the viewport, let's set the colour to red:

![alt text](image/expressions/generate_image.png "Generate image data")


## Expressions on an image

Possumwood's expression language is based on [ExprTk](https://github.com/ArashPartow/exprtk) - a simple scripting language framework for C++. The per-pixel manipulation is implemented in the `images/per_pixel_expr` node, which needs to be plugged between the `generate` node and the `image_display` network:

![alt text](image/expressions/per_pixel_expr.png "Per-pixel expression node")

The default expression generates a simple "rainbow" polygon:

```
r := x / width;
g := y / height;
b := max(0, 1-r-g);
```

This expression uses a number of predefined constants and variables - the `r`, `g` and `b` are read-write variables - they include the input RBG values (in range 0..1), and can be changed to alter each pixel's value; `width` and `height` are constants, holding the width and height of the image.

To explore which variables are accessible in a node, just click on the `variables` button, which will bring up a list of accessible symbols:

![alt text](image/expressions/variables.png "Variables")

As this particular node only iterates over pixel values, it does not allow for resampling of the image, or for accessing other pixels of the image (a later tutorial will cover these use-cases).


## Checkerboard

As a slightly more advanced example, we can create a checkerboard pattern using modulo function:


```
var grid := 5;

r := x % (width / grid) < width/grid/2;
g := y % (height / grid) < width/grid/2;

b := max(0, 1-r-g);
```

![alt text](image/expressions/checkerboard.png "Checkerboard pattern")


## Additional parameters

While expressions are already quite a powerful tool for image manipulation, allowing the user to specify parameters outside the code (i.e., via a UI element) can make them even more useful. This is even more important when wrapping a complex graph into a single `network` node, as most examples available in the toolbar do.

Let's start with a simple "flower" expression:

```
// -1..1 parameterisation with [0,0] in the centre
var u := (x / width - 0.5) * 2.0;
var v := (y / height - 0.5) * 2.0;

// parameter represents an angle
var param := abs(atan2(u, v) / 3.1415);
// distance to the centre
var dist := 1.0 - sqrt(u*u  + v*v);

// the number of petals
var petals := 5;

// the "flower" function, combining an angular modulo with distance from the centre
r := dist + abs((1/petals - param % (2/petals)) * petals / 2);
r := max(0, r);

// thresholding
if (r < 0.5)
	r := 0.1;
else
	r := 1;

// a white flower - all 3 channels have the same value
g := r;
b := g;
```

![alt text](image/expressions/flower_static.png "Flower")

## Wrapping up

The number of petals in the expression above can be seen as a parameter. To expose it in the UI, we can use the `expressions/unsigned_constant` node, change the constant name to `petals` and its value to 6. We also need to remove the `petals` variable from the code - this value is now provided using an additional node. This will lead to the following setup:

![alt text](image/expressions/flower_petals.png "Flower, with petals as a variable")

By wrapping the setup in a `network` node, we can create a single "flower node", with the number of petals exposed as its parameter:

![alt text](image/expressions/network_inside.png "Flower, as a network (inside view)")


The name of the exposed parameter is derived from the name of the node - to expose a parameter named `petals`, we need to rename the input node appropriately.

This leads to a single network node with one parameter, representing all the functionality described above:

![alt text](image/expressions/final.png "Flower, as a network (outside view)")
