# Data Storage

BHAPI provides several types of custom data storages to handle different thing. Here is a short list of them.

### Common storage:
- [Registry](#registry)
- [CircleCache](#circlecache)
- [EnumArray](#enumarray)
- [ExpandableArray](#expandablearray)
- [ExpandableCache](#expandablecache)
- [PermutationTable](#permutationtable)
- [IncrementalPermutationTable](#incrementalpermutationtable)
- [MultiThreadStorage](#multithreadstorage)
- [Resource](#resource)
- [WorldCache](#worldcache)

### Mathematical storage:
- [Matrix4x4](#matrix4x4)
- [Vec2F](#vec2f)
- [Vec2I](#vec2i)
- [Vec3F](#vec3f)
- [Vec3I](#vec3i)

---

## Common storage:

### Registry

Data storage that stores data in `key -> value` scheme where key is `Identifier` and value is generic.

You can request both `key -> value` and `value -> key` from Registry.

**Where used:** BHAPI content storage (blocks, items)

---

### CircleCache

Cache storage that will get next cached element from an array in circle (when index reaches the end
of a cache it becomes 0).

Cache should be filled using `fill()` method or with other ways before usage
to avoid `NullPointerException`.

**Where used:** Different caches, in many cases for vectors and in rendering.

---

### EnumArray

A storage with `key -> value` scheme where key is `enum`. The purpose of that storage is
to provide very fast access to data with readable fixed keys.

**Where used:** Rendering (RenderLayer), some other code parts.

---

### ExpandableArray

Array with some properties of list. It will extend itself if necessary.

Differences from list:
- Will try to minimise extends (use index + 64 to add a bit more space)
- Can accept values into unexisting index (will be exapanded to it)

Limitations:
- Like other arrays will have positive indexes started from 0

**Where used:** Effective blockstates cache.

---

### ExpandableCache

Will provide a stored generic instance on each `get` call until it reach stored values limit,
will create a new instances and store them inside after that.

**Where used:** ChunkUpdater positions cache.

---

### PermutationTable

Table that stores a sequens of random numbers. Used as fast random generator.

**Where used:** Block updates, block rendering.

---

### IncrementalPermutationTable

Permutation table that will change interval of intenal getter index.
Will produce much more random sequences then normal PermutationTable.

**Where used:** Block updates.

---

### MultiThreadStorage

Store generic data for each thread, will get or create data on `get` call.

**Where used:** Multithreading processes (chunk saving, biome sources, etc).

---

### Resource

Will store origin, path and stream of game resources.

**Note:** should be closed after usage.

**Where used:** In all resource loading processes (models, textures, json, other files).

---

### WorldCache

Cache with fixed size that have center and will provide data depending on it.
When center moves cache elements will be updated to follow new positions.

**Where used:** Client chunk data storage, rendering.

---

## Mathematical storage:

### Matrix4x4
Represents 4x4 matrix, used to make transforms like rotations and scaling on vectors.

### Vec2F
Mutable vector with 2 coordinates (x, y) of float type.

### Vec2I
Mutable vector with 2 coordinates (x, y) of int type.

### Vec3F
Mutable vector with 3 coordinates (x, y, z) of float type.

### Vec3I
Mutable vector with 3 coordinates (x, y, z) of int type.