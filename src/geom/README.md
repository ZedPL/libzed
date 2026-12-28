# `libzed::geom` — Spatial Indices (BVH & R-Tree) and Computational Geometry (Convex Hull & GJK/EPA)

`libzed::geom` (`src/geom/`) provides pure-Zed, strict-IEEE `f64` computational geometry and spatial indexing primitives with **zero ambient capabilities (`PortCaps = []`)** and zero external dependencies.

The package is split into two primary domains:

1. **Spatial Indices (`src.geom.bvh_rtree`):** Flat-arena Surface-Area-Heuristic (SAH) Bounding Volume Hierarchies (`O(n log n)` build, iterative zero-allocation slab ray queries, closest-hit traversal) and path-copying persistent R-Trees with quadratic splits and structural-invariant verifiers.
2. **2D Convex Hull & 3D Collision (`src.geom.gjk_convex_hull`):** Andrew's monotone-chain 2D convex hull (`O(n log n)` iterative bottom-up merge sort, Shewchuk-style `orient2d_f64` orientation predicate, polygon area and containment) plus 3D Gilbert-Johnson-Keerthi (GJK) intersection and Expanding Polytope Algorithm (EPA) penetration-depth / contact-normal queries.

All public constructors and entry points validate finiteness and geometric bounds fail-closed (`#invalidAabb`, `#invalidRay`, `#invalidCapacity`, `#emptyInput`, `#nonFinite`), and all tree traversals and sorts are strictly iterative to guarantee bounded stack usage under Zed's Perceus memory model.

---

## 1. Quick Start — SAH BVH Construction & Ray Queries

Build a flat-arena SAH BVH from validated `Aabb` boxes, verify its structural invariants, and run both AABB overlap queries and closest-hit ray queries:

```zed
PortCaps = [];

import src.geom.bvh_rtree.{
    Aabb,
    RayHit,
    aabb_make,
    bvh_build,
    bvh_closest_ray_hit,
    bvh_query_aabb,
    bvh_validate_invariants,
    ray3_make,
};

example_bvh_raycast() -> RayHit | #invalidAabb | #invalidRay | #emptyInput {
    b0 = match aabb_make(0.0, 0.0, 0.0, 1.0, 1.0, 1.0) {
        #invalidAabb -> #invalidAabb,
        v -> v,
    };
    b1 = match aabb_make(3.0, 0.0, 0.0, 4.0, 1.0, 1.0) {
        #invalidAabb -> #invalidAabb,
        v -> v,
    };
    match (b0, b1) {
        (#invalidAabb, _) -> #invalidAabb,
        (_, #invalidAabb) -> #invalidAabb,
        (box0, box1) -> match bvh_build([box0, box1]) {
            #emptyInput -> #emptyInput,
            #invalidAabb -> #invalidAabb,
            bvh -> match ray3_make(-2.0, 0.5, 0.5, 1.0, 0.0, 0.0) {
                #invalidRay -> #invalidRay,
                ray -> {
                    _ = bvh_validate_invariants(bvh);
                    _ = bvh_query_aabb(bvh, box0);
                    bvh_closest_ray_hit(bvh, ray, 100.0)
                },
            },
        },
    }
}
```

---

## 2. Persistent Path-Copying R-Tree

`RTree` updates use path copying so earlier snapshots remain immutable and queryable after subsequent insertions:

```zed
PortCaps = [];

import src.geom.bvh_rtree.{
    aabb_make,
    rtree_empty,
    rtree_insert,
    rtree_query_aabb,
    rtree_validate_invariants,
};

example_persistent_rtree() -> bool {
    match rtree_empty(4) {
        #invalidCapacity -> false,
        rt0 -> match aabb_make(0.0, 0.0, 0.0, 2.0, 2.0, 2.0) {
            #invalidAabb -> false,
            b0 -> match aabb_make(1.0, 1.0, 1.0, 3.0, 3.0, 3.0) {
                #invalidAabb -> false,
                b1 -> match rtree_insert(rt0, 10, b0) {
                    #invalidAabb -> false,
                    rt1 -> match rtree_insert(rt1, 20, b1) {
                        #invalidAabb -> false,
                        rt2 -> {
                            hits1 = rtree_query_aabb(rt1, b1);
                            hits2 = rtree_query_aabb(rt2, b1);
                            rtree_validate_invariants(rt2) && hits1.len == 1 && hits2.len == 2
                        },
                    },
                },
            },
        },
    }
}
```

---

## 3. 2D Convex Hull & 3D GJK/EPA Collision Detection

Compute a counter-clockwise 2D convex hull with `convex_hull_2d`, query area and point containment, and run 3D GJK + EPA penetration queries on convex point clouds:

```zed
PortCaps = [];

import src.geom.gjk_convex_hull.{
    EpaHit,
    Vec2,
    Vec3,
    convex_hull_2d,
    gjk_epa_collide,
    gjk_intersects,
    hull_2d_area,
    hull_2d_contains_point,
};

example_hull_and_gjk() -> bool {
    pts = [
        Vec2(x: 0.0, y: 0.0),
        Vec2(x: 2.0, y: 0.0),
        Vec2(x: 2.0, y: 2.0),
        Vec2(x: 0.0, y: 2.0),
        Vec2(x: 1.0, y: 1.0),
    ];
    hull_ok = match convex_hull_2d(pts) {
        #emptyInput -> false,
        #nonFinite -> false,
        hull -> hull.len == 4
            && hull_2d_area(hull) == 4.0
            && hull_2d_contains_point(hull, Vec2(x: 1.0, y: 1.0), 1e-9),
    };

    tet_a = [
        Vec3(x: 0.0, y: 0.0, z: 0.0),
        Vec3(x: 2.0, y: 0.0, z: 0.0),
        Vec3(x: 0.0, y: 2.0, z: 0.0),
        Vec3(x: 0.0, y: 0.0, z: 2.0),
    ];
    tet_b = [
        Vec3(x: 0.25, y: 0.25, z: 0.25),
        Vec3(x: 2.25, y: 0.25, z: 0.25),
        Vec3(x: 0.25, y: 2.25, z: 0.25),
        Vec3(x: 0.25, y: 0.25, z: 2.25),
    ];
    gjk_ok = match gjk_intersects(tet_a, tet_b) {
        #emptyInput -> false,
        #nonFinite -> false,
        hit -> hit,
    };
    epa_ok = match gjk_epa_collide(tet_a, tet_b) {
        #emptyInput -> false,
        #nonFinite -> false,
        epa -> epa.hit && epa.depth > 0.0,
    };
    hull_ok && gjk_ok && epa_ok
}
```

---

## 4. Public API Reference

### Spatial Indices (`src/geom/bvh_rtree.zed`)

#### Exported Types

| Type | Definition / Fields | Purpose |
|---|---|---|
| `Aabb` | `struct Aabb { x0: f64, y0: f64, z0: f64, x1: f64, y1: f64, z1: f64 }` | 3D axis-aligned bounding box with finite bounds (`x0 <= x1`, `y0 <= y1`, `z0 <= z1`) |
| `Ray3` | `struct Ray3 { ox: f64, oy: f64, oz: f64, dx: f64, dy: f64, dz: f64 }` | 3D ray with finite origin `(ox, oy, oz)` and non-zero finite direction `(dx, dy, dz)` |
| `RayHit` | `struct RayHit { id: int, t: f64 }` | Closest ray hit result (`id == -1` and `t == -1.0` on miss) |
| `BvhNode` | `struct BvhNode { bounds: Aabb, left: int, right: int, start: int, count: int }` | Flat-arena BVH node (`count > 0` for leaves, `left`/`right >= 0` for internal nodes) |
| `Bvh` | `struct Bvh { nodes: [BvhNode], prim_ids: [int], prim_boxes: [Aabb], root: int }` | Immutable SAH Bounding Volume Hierarchy |
| `RTreeNode` | `struct RTreeNode { is_leaf: bool, bounds: Aabb, child_boxes: [Aabb], child_ids: [int] }` | Persistent R-Tree leaf or internal node |
| `RTree` | `struct RTree { nodes: [RTreeNode], root: int, max_entries: int, count: int }` | Path-copying persistent R-Tree spatial index (`max_entries >= 4`) |

#### Exported Functions

| Function | Signature | Purpose |
|---|---|---|
| `aabb_is_valid` | `(b: Aabb) -> bool` | Checks that all six bounds are finite and `min <= max` on every axis |
| `aabb_make` | `(x0: f64, y0: f64, z0: f64, x1: f64, y1: f64, z1: f64) -> Aabb \| #invalidAabb` | Validates and constructs an `Aabb` |
| `ray3_make` | `(ox: f64, oy: f64, oz: f64, dx: f64, dy: f64, dz: f64) -> Ray3 \| #invalidRay` | Validates finite origin and non-zero finite direction |
| `aabb_union` | `(a: Aabb, b: Aabb) -> Aabb` | Returns the tight enclosing AABB of `a` and `b` |
| `aabb_surface_area` | `(b: Aabb) -> f64` | Computes surface area `2 * (dx*dy + dy*dz + dz*dx)` |
| `aabb_volume` | `(b: Aabb) -> f64` | Computes volume `dx * dy * dz` |
| `aabb_intersects` | `(a: Aabb, b: Aabb) -> bool` | Closed-interval AABB overlap test (touching faces/edges count as intersecting) |
| `aabb_contains_box` | `(o: Aabb, i: Aabb) -> bool` | Returns `true` iff outer box `o` fully encloses inner box `i` |
| `ray_aabb_hit` | `(ray: Ray3, b: Aabb, t_max: f64) -> f64` | Zero-allocation slab ray-AABB test on `[0.0, t_max]` (returns entry `t >= 0.0` or `-1.0`) |
| `bvh_build` | `(boxes: [Aabb]) -> Bvh \| #emptyInput \| #invalidAabb` | Builds a flat-arena SAH BVH over `boxes` |
| `bvh_query_aabb` | `(bvh: Bvh, query: Aabb) -> [int]` | Returns all primitive IDs whose AABB overlaps `query` |
| `bvh_query_ray` | `(bvh: Bvh, ray: Ray3, t_max: f64) -> [int]` | Returns all primitive IDs hit by `ray` within `[0.0, t_max]` |
| `bvh_closest_ray_hit` | `(bvh: Bvh, ray: Ray3, t_max: f64) -> RayHit` | Returns the closest primitive hit within `[0.0, t_max]` (`id == -1` on miss) |
| `bvh_validate_invariants` | `(bvh: Bvh) -> bool` | Verifies every parent node encloses its children and leaf boxes |
| `rtree_empty` | `(max_entries: int) -> RTree \| #invalidCapacity` | Creates an empty persistent R-Tree (`max_entries >= 4`) |
| `rtree_insert` | `(rt: RTree, id: int, box: Aabb) -> RTree \| #invalidAabb` | Persistently inserts `(id, box)` via path copying with quadratic splits |
| `rtree_query_aabb` | `(rt: RTree, query: Aabb) -> [int]` | Returns all inserted IDs whose AABB overlaps `query` |
| `rtree_validate_invariants` | `(rt: RTree) -> bool` | Verifies node capacities and parent-encloses-child AABB invariants |

---

### 2D Convex Hull & 3D GJK/EPA (`src/geom/gjk_convex_hull.zed`)

#### Exported Types

| Type | Definition / Fields | Purpose |
|---|---|---|
| `Vec2` | `struct Vec2 { x: f64, y: f64 }` | 2D Euclidean point / vector (`f64`) |
| `Vec3` | `struct Vec3 { x: f64, y: f64, z: f64 }` | 3D Euclidean point / vector (`f64`) |
| `EpaHit` | `struct EpaHit { hit: bool, depth: f64, normal: Vec3 }` | 3D GJK + EPA collision outcome (`depth` and unit separation `normal` when `hit == true`) |

#### Exported Functions

| Function | Signature | Purpose |
|---|---|---|
| `vec2_make` | `(x: f64, y: f64) -> Vec2 \| #nonFinite` | Validates finite coordinates and constructs `Vec2` |
| `vec3_make` | `(x: f64, y: f64, z: f64) -> Vec3 \| #nonFinite` | Validates finite coordinates and constructs `Vec3` |
| `orient2d_f64` | `(ox: f64, oy: f64, ax: f64, ay: f64, bx: f64, by: f64) -> f64` | 2D orientation determinant `(a - o) x (b - o)` |
| `v2_cross` | `(o: Vec2, a: Vec2, b: Vec2) -> f64` | 2D cross product `orient2d_f64(o.x, o.y, a.x, a.y, b.x, b.y)` |
| `v3_add` / `v3_sub` / `v3_neg` / `v3_scale` | `(a: Vec3, ...) -> Vec3` | Component-wise 3D vector addition, subtraction, negation, and scalar scaling |
| `v3_dot` / `v3_cross` / `v3_norm` | `(a: Vec3, ...) -> f64 \| Vec3` | 3D dot product, cross product, and Euclidean norm |
| `convex_hull_2d` | `(pts: [Vec2]) -> [Vec2] \| #emptyInput \| #nonFinite` | Andrew's monotone-chain 2D convex hull in counter-clockwise order |
| `hull_2d_area` | `(hull: [Vec2]) -> f64` | Unsigned shoelace area of a 2D polygon (`0.0` for `< 3` vertices) |
| `hull_2d_contains_point` | `(hull: [Vec2], p: Vec2, eps: f64) -> bool` | Point-in-convex-polygon test with boundary tolerance `eps` (handles 1-, 2-, and >=3-vertex hulls) |
| `support_point_cloud` | `(pts: [Vec3], dir: Vec3) -> Vec3` | Returns the extreme point in `pts` maximizing `v3_dot(p, dir)` |
| `minkowski_support` | `(a: [Vec3], b: [Vec3], dir: Vec3) -> Vec3` | Minkowski difference support `support(a, dir) - support(b, -dir)` |
| `gjk_intersects` | `(a: [Vec3], b: [Vec3]) -> bool \| #emptyInput \| #nonFinite` | 3D GJK intersection test between two convex point clouds |
| `gjk_epa_collide` | `(a: [Vec3], b: [Vec3]) -> EpaHit \| #emptyInput \| #nonFinite` | 3D GJK + EPA collision returning penetration depth and unit normal on overlap |

---

## 5. Submodule & Contents Map (`src/geom/`)

| File | Role | Capabilities | Summary |
|---|---|---|---|
| `src/geom/bvh_rtree.zed` | Public spatial index module | `PortCaps = []` | `Aabb`, `Ray3`, `RayHit`, SAH `Bvh` build/query/validate, persistent path-copying `RTree` insert/query/validate |
| `src/geom/bvh_rtree_math.zed` | Internal (`@docHidden`) math helpers | `PortCaps = []` | Strict-IEEE finiteness checks, bounds-checked array helpers, AABB area/volume, and ray-slab arithmetic used by `bvh_rtree.zed` |
| `src/geom/gjk_convex_hull.zed` | Public geometry & collision module | `PortCaps = []` | `Vec2`/`Vec3`, 2D monotone-chain convex hull (`convex_hull_2d`, `hull_2d_area`, `hull_2d_contains_point`), 3D `gjk_intersects`, and `gjk_epa_collide` |
| `src/geom/tests/geom_bvh_tests.zed` | Unit & branch-coverage tests | `PortCaps = []` | Full branch coverage for `bvh_rtree_math`, SAH `Bvh` build/queries/invariants, and persistent `RTree` splits/queries |
| `src/geom/tests/geom_gjk_tests.zed` | Unit & branch-coverage tests | `PortCaps = []` | Full branch coverage for 2D convex hull, containment, and 3D GJK/EPA across cubes, tetrahedra, octahedra, icosahedra, and degenerate simplices |

---

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check both test suites
zedc check src/geom/tests/geom_bvh_tests.zed
zedc check src/geom/tests/geom_gjk_tests.zed

# Run unit and coverage tests
zedc test src/geom/tests/geom_bvh_tests.zed
zedc test src/geom/tests/geom_gjk_tests.zed
```
