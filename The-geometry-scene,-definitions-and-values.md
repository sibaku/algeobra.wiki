# GeometryScene

Objects in a scene are managed by the `GeometryScene` object. This object takes care of managing objects and updating them if needed.

Objects can be added, removed and updated. Each object has a property that can be updated as well, for example this can be used for drawing customization. 

Events can be registered for update, removal and property updates. This can be used for things such as drawing, where you might redraw on any change.

## Geometry scene entries
 
An entry in a scene is defined by two parts: A definition and creation infos. 

A definition is any type of object that has a field `compute` that is a function. From this definition, a value is computed. More about that below. Definitions should be added via the `add` method. This will return a number that is used as a handle to reference the created objects.

A definition may depend on a number of dependencies and parameters. These are grouped into the creation info and modeled by a simple class `CreateInfo`. `CreateInfo` contains 3 fields: 

* `name`
  * The name of the creation info. This is used to differentiate different types of infos, so a definition can look for the appropriate fields and use them accordingly
* `dependencies`
  * The values of other objects that the definition depends on. More in the section below about dependencies
* `params`
  * Parameters to be passed to the definition that are not dependent on any other object. These could just be options with which to calculaate the actual values

All algeobra predefined definition classes will have static methods prefixed by `from` to create the appropriate creation infos, from which you can access the appropriate documentation. 

### Dependencies

Dependencies are specified by arrays, with each item representing a dependency or a flat object with key -> value pairs. **IMPORTANT: Dependencies are specified using the handles returned by the scene object! You don't need to manually insert values here!** (There is an exception, but this will be covered somewhere else). The definition's `compute` method will receive an info object with the same structure as the one specified by the user and filled with the values of the dependencies. Not all definitions require creation infos. For example, the Definition of a 2D Point `DefPoint` can be created with fixed values for x and y and no other info is needed.

When adding a new definition, passing null will use the fixed object `EMPTY_INFO` as creation info (you can of course pass this yourself instead of null to be more explicit). This specifies no dependencies and parameters and may also be used to check if correct information was passed.

Additionally, you might specifiy some dependencies to be optional. This is signified by the special value `EMPTY`. The predefinied `from` methods will have all optional values set to `EMPTY` by default. Continuing with the example of a point. You might specify a fixed x coordinate, but make the y coordinate depend on another value. The `DefPoint.fromCoordinates` static methods allows to pass in optional x and y dependencies. If you place a dependency for y, only that value will be set in the `compute` method, leaving x fixed.


### Values

A definition's `compute` method results in a value. What this value is fully depends on the definition and there aren't actually any constraints, though in general the predefined functionality will have certain assumptions. 

In general, all values computed by the predefined functions will be in the following three categories:

1. `INVALID`
  * This special value object indicates, that the definition is not defined. This does not mean, that the wrong parameters/dependencies were passed, but instead that the value can't be computed. For example, the intersection of two disjunct line segments does not exist. When another definition depends on an object that results in `INVALID`, the object itself will be `INVALID` (you can change this for some use cases, for example gathering a set of intersections, where some might not exists). This behaviour ensures that you can define objects that depend on the existance of others without worrying whether they exist. If you let a line pass through a non-existent intersection point, the line will just not exist until the intersection does
2. Typed objects
  * An object with a field `type` indicating its type, for example there are predefined types for things like numbers, points, lines or arcs. The type can be used to check, if dependencies are correct using the `assertType` function. This way was chosen instead of fixed classes, in that it allows for easy handling of different kind of intersections and closest point operations, as well as drawing. With clases, to get a useable intersection class hierarchy requires a lot of additional effort and things like double dispatch, so the simpler method of just passing objects with fields makes this easier. All of these predefined have a corresponding `make...` function that creates an object with the appropriate fields and type.
3. Arrays of typed objects
  * Sometimes, it makes sense to return an array instead of just one object. For example in the case of two objects intersecting in multiple points. The default drawing function will spread out all arrays and draw the contained values as if they where unique objects

The `from...` methods of the predefined definitions all specify the type of objects that are required.

For your own code, you aren't bound by these rules. Aside from `INVALID`, there are no special types of objects. Especially for intermediate values, you might just want to store an arbitrary object for later use.
