This format is the simpler representation of .OBJ file format without unused values.

# Structure
The Model Composite can be represented as a 1 level tree, which root can have N nodes, but nodes don't have child nodes.
"Root" here is a model container,that has only its name (model name) and a list of nodes.
"Node" can be thought as .OBJ file with stripped down functionality, that has All the values including material properties.
For example, a basic tree model (tree, I mean plant) will have name 'tree' and 2 child nodes: 'trunk' and 'leaves' Trunk will have material WOOD and itsown properties,texture and mesh, leaves will have their own.

The format has 2 goals to accomplish:
1. Make a composite model with multiple textures mapped to it. Basically, .OBJ file format can have only 1 texture per object, when .MMC format can have multiple so-called "parts" with multiple textures attached to them: each "part" represents a single .OBJ file.

2. Save memory on unused and redundant data found in .OBJ file: now the values are stored not line-by-line with a corresponding letter (like vn or vt), but as a stream with a latter on the beginning only, which will optimize the file size. Since this is an internal Maribel format not used elsewhere, we can make functionality as specific as we need for our needs (i.e. not storing 2D vectors for vertices, but 3D only).

# Supported variables
## nm (name)
Name of the Root. String.

## o (object)
Name of a node. String.

## sd (shine damper)
Light damping factor, represents how shiny the node is. 0 - 100% bright, 1 - 100% light absorbed. Float.

## rf (reflectivity)
How much of the light is reflected. 0 - all light is absorbed, 1 - all light is reflected. Float.

## tx (texture path)
Path to the texture file. Mind that the path origin is assets/textures, so the path should start from this root. 

## tr (transparency)
How transparent is an object (0 - not transparent, 1 - transparent). Boolean. (1 = true, 0 = false).

## mt (material)
Object's material. Used for physics mainly. String.

## vc (vertices)
Vertex positions. Can be streamed how you want, when read, will be split in groups of 3 (3D) positions, which will count as 'vertex'. Float.

## vt (texture vertices)
Texture positions. Can be streamed how you want, when read, will be split in groups of 2 (2D) positions, which will count as 'vertex'. Float.

## vn (normal vertices)
Normal vertex positions. Amount should equal to the amount of polygons. Can be streamed how you want, when read, will be split in groups of 3 (3D) positions, which will count as 'vertex'. Float.

## in (indices)
Indices of the vertices. (order in which vertices are being rendered). Doesn't group because vertices can have multiple indices. Integer.

# Example of .MMC model
This is just a metal cube with a glass panel inside (stupid, eh?)

```
nm cube
o part
sd 1
rf 1
tx cube
tr 0
mt metal
vc
-0.5 0.5 -0.5
-0.5 -0.5 -0.5
... (saving space, here goes the rest of vertices)
0.5 -0.5 0.5
vt
0 0
0 1
... (saving space, here goes the rest of vertices)
1 0
vn
0 1 3
3 1 2
... (saving space, here goes the rest of vertices)
23 21 22
in
0 1 3
3 1 2
... (saving space, here goes the rest of vertices)
3 21 22
o plane
sd 0.5
rf 0.5
tx window
tr 1
mt glass
vc
-2.5 -2.5 2.5
2.5 -2.5 2.5
-2.5 -2.5 -2.5
2.5 2.5 2.5
vt
0 0 
1 0
1 1
0 1
vn
0 1 0
in
1 1 1 2 2 1 4 3 1 3 4 1
```

# MMC API in Maribel
For this format we have 2 classes:
1. ModelComposite
2. MCPart

## ModelComposite
This is "Root". It has a String name and a map of nodes, mapped by their names (hence, the node names must be unique).
Also it has several methods how to build a Model Composite:

_create(String name, MCPart ... nodes)_
creates a model based on the name and given nodes.
Example:
```
create("biba", part1, part2,part3);
```

_loadFromJson(String filename, BufferObjectLoader loader)_
creates a model from JSON file. Requires a buffer object loader.
Example:
```
loadFromJson("bibaJson", loader);
```

_loadFromMMC(String filename, BufferObjectLoader)_
creates a model from MMC file. Requires a buffer object loader.
Example is same as Json. This is the **MOST PREFERABLE** way of how to load an MMC object because MMC file takes the least space.

_getNode(String name)_
Returns a node by name.

_getNodeNames()_
Returns a set of all node names of this root.

_getName()_
Returns a name of the root.

_nodeCount()_
Returns the count of nodes on this root.

_setNode(MCPart node)_
Adds a new node or replaces the existing one.

_removeNode(String name)_
Removes a node by its name.

## MCPart
This is "Node". Has different values:
1. name [string]
2. material [string]
3. shine damper [float]
4. reflectivity [float]
5. transparency [boolean]
6. mesh [Mesh]
7. texture [Texture]

Mesh and texture are different objects that can be either a part of .OBJ model or .MMC model, hence they aren't discussed on this page. It'll be said only that they contain mesh object and a texture to map on this object. ( o b v i o u s l y )
Has getters and setters for these parameters.

## TODO
Need to add the ability to modify separate nodes, move them and rotate, so it's possible to make animations.
