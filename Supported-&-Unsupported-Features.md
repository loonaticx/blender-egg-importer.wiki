Most features supported by bam2egg are implemented.  In particular, however,
animation support is not yet finished.  Many other features still need to be
tested.

# Supported Features
- .egg.pz and .egg.gz files
- Basic geometry, incl. tristrips and trifans
- Custom normals
- Vertex colors
- All transform types
- Materials
- Textures
- Multitexture modes (modulate, add, decal, blend, normal, glow, gloss, etc.)
- Tags (as game properties)
- Collide and ObjectType (as game properties)
- Collision masks (as game properties)
- Coordinate system conversion
- Multiple UV coordinate sets
- Armatures, skinning
- Default animation pose
- Bone animations
- Morph targets
- YABEE/flt2egg-style external references ('file' game property)

# Unimplemented Features
- Shear animations are not supported at present. 
- Lines, patches
- NURBS surfaces and curves
- Level of detail
- Support recursive external references
- Translate texture combine modes to material nodes

# Limitations
Panda3D does not have a concept of "bone length"; the importer does some
clever tricks to guess what the original bone length might have been, but some
bones may look wrong.  This should not negatively affect skinning, however.