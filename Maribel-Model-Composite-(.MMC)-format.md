This format is the simpler representation of .OBJ file format without unused values.
The format has 2 goals to accomplish:
1. Make a composite model with multiple textures mapped to it. Basically, .OBJ file format can have only 1 texture per object, when .MMC format can have multiple so-called "parts" with multiple textures attached to them: each "part" represents a single .OBJ file.

2. Save memory on unused and redundant data found in .OBJ file: now the values are stored not line-by-line with a corresponding letter (like vn or vt), but as a stream with a latter on the beginning only, which will optimize the file size. Since this is an internal Maribel format not used elsewhere, we can make functionality as specific as we need for our needs (i.e. not storing 2D vectors for vertices, but 3D only).

#Supported variables
##nm (name)
Name of the Root. String.

##o (object)
Name of a node. String.

##sd (shine damper)
Light damping factor, represents how shiny the node is. 0 - 100% bright, 1 - 100% light absorbed. Float.

##rf (reflectivity)
How much of the light is reflected. 0 - all light is absorbed, 1 - all light is reflected. Float.

##tx (texture path)
Path to the texture file. Mind that the path origin is assets/textures, so the path should start from this root. 

##tr (transparency)
How transparent is an object (0 - not transparent, 1 - transparent). Boolean. (1 = true, 0 = false).

##mt (material)
Object's material. Used for physics mainly. String.

##vc (vertices)
Vertex positions. Can be streamed how you want, when read, will be split in groups of 3 (3D) positions, which will count as 'vertex'. Float.

##vt (texture vertices)
Texture positions. Can be streamed how you want, when read, will be split in groups of 2 (2D) positions, which will count as 'vertex'. Float.

##vn (normal vertices)
Normal vertex positions. Amount should equal to the amount of polygons. Can be streamed how you want, when read, will be split in groups of 3 (3D) positions, which will count as 'vertex'. Float.

##in (indices)
Indices of the vertices. (order in which vertices are being rendered). Doesn't group because vertices can have multiple indices. Integer.

#Example of.MMC model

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