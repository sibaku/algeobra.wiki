# HTML Canvas Boilerplate

You can implement your own drawing functionality, but for a HTML canvas and the default types, some functionality is implemented. This includes the following:

* Painting a scene on a canvas
  * Specify a background
  * Each object can be styled individually, but default styles exist
  * Optional z-ordering
  * Automatic redraw on changes (will queue up draw calls, so that an update chain will not trigger multiple draws)
  * Optionally resizes the canvas, so it has a certain percentage of some target element's size
  * Abstract viewport that automatically adjusts to the given canvas to always show at least the requested view
* Basic point manipulation
  * Move around points with a mouse or touchscreen
  * Specify interaction radii
  * Point to check and point to handle can be specified separately. This can be used to move objects constrained to some other object, like an arc

The following shows code to import all the functionality and draw a draggable point with a coordinate system:

``` js
import * as alg from "https://cdn.jsdelivr.net/gh/sibaku/algeobra/algeobra.js";
import * as vis from "https://cdn.jsdelivr.net/gh/sibaku/algeobra/algeobraCanvas.js";


function makeScene(canvas){
	
  // create a new scene
  const scene = new alg.GeometryScene();
  
  // DiagramCanvas creates an abstract diagram for a given canvas
  // we specify a requested viewport
  // canvas y goes downward from the top, which clashes with the usual maths coordinate system. Specifying flipY : true automatically flips the canvas coordinates
  const diagram = new vis.DiagramCanvas({ x0: -3, y0: -3, x1: 3, y1: 3, flipY: true, canvas });
  // DiagramPainter paints the scene and updates the canvas when changes occur
  // we specify a basic background
  const diagPainter = new vis.DiagramPainter(scene, diagram, {
    bg: vis.BASIC_BACKGROUND_CONFIG,
  });


  // styling of the point
  const pointStyle = { r: 8, fillStyle: "rgb(128,0,0)" };
  // z value that we use for points
  const pointZ = 0;
  // define a point
  const p0 = scene.add(new alg.DefPoint(0, 0), alg.EMPTY_INFO, { z: pointZ, style: pointStyle });

  // Basic point manipulation functionality
  const manip = vis.PointManipulator.createForPoints(scene, diagram.coordinateMapper, diagram.canvas, [p0], 40);

}

```

The result will look like this:

![point_boilerplate](https://user-images.githubusercontent.com/3907633/230196783-6eee4acd-5841-4b6a-9be9-7377705f7539.png)

See this in action here: https://jsfiddle.net/ev7j6rnz/
