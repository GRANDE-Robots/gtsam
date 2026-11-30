# Information for Developers

## Coding Conventions

* Classes and types use `UpperCamelCase`; methods and functions use `lowerCamelCase`.
* Apart from those naming conventions, we adopt Google C++ style.
* Use meaningful variable names, e.g. `measurement` not `msm`, avoid abbreviations.

### Eigen Fixed-Size and Dynamic Storage

Use fixed-size types such as `Matrix3`, `Matrix23`, and `Vector6` when
dimensions are known at compile time, especially for `OptionalJacobian`
outputs. Fixed-size types store their coefficients inline and avoid unnecessary
dynamic allocation and fixed/dynamic conversions.

Use `Matrix` and `Vector` when dimensions are determined at runtime or when an
existing API explicitly requires a dynamic type.

When assigning to a fixed-size Jacobian, prefer writing directly to it or using
a fixed-size temporary:

```cpp
if (H) {
  *H = Matrix3{{1.0, 0.0, 0.0},
               {0.0, 1.0, 0.0},
               {0.0, 0.0, 1.0}};
}
```

Use flat initializer lists for vectors and nested initializer lists for
matrices:

```cpp
Vector3 vector{1.0, 2.0, 3.0};
Matrix23 matrix{{1.0, 2.0, 3.0},
                {4.0, 5.0, 6.0}};
```

### Header-Wrapper Parameter Name Matching

Match parameter names exactly in the C++ declaration and the `.i` interface so Doxygen carries the documentation into the Python docstring. Rename both together. For inherited methods, use the declaring base class as the reference, for example `LieGroup::logmap` in `Lie.h` when wrapping `Pose2.logmap`.

## Wrapper Maintenance: How to fix C++ GTSAM functions not showing up in Python

First build and import the unmodified Python bindings on your platform. [Installation](INSTALL.md) · [Python build instructions](python/README.md)

```mermaid
flowchart LR
    H["Find the C++ declaration"] --> I["Add its signature to the matching .i class"]
    I --> B["Rebuild GTSAM with Python bindings"]
    B --> P["Reinstall the Python package"]
    P --> V["Import gtsam and check the method"]
```

| C++ declaration | Interface file |
| --- | --- |
| `gtsam/geometry/Pose3.h` | `gtsam/geometry/geometry.i` |
| `gtsam/navigation/ImuFactor.h` | `gtsam/navigation/navigation.i` |

Qualify types with their namespaces, such as `gtsam::` or `Eigen::`. Follow neighboring declarations for supported vector and Jacobian types. For example, a fixed-size `VectorN` may need `gtsam::Vector` in the interface. [Wrapper syntax](https://github.com/borglab/wrap/blob/master/DOCS.md)

### Possible remaining issues

| Symptom | Check |
| --- | --- |
| Generated wrapper fails to compile | Namespaces, semicolons and supported types in the new declaration. Verify CMake's Python interpreter and regenerate stale output. |
| Import succeeds but the method is missing | Verify you reinstalled the rebuilt package for that interpreter. An old install may need uninstalling first. On Windows, recopy the rebuilt `.pyd` files and follow the platform rebuild steps. |

## Windows

Windows shared-library builds require public symbols with out-of-line definitions
to use the export macro for the library that owns them. Use `GTSAM_EXPORT` for
the stable `gtsam` library and `GTSAM_UNSTABLE_EXPORT` for `gtsam_unstable`.

For example:

```cpp
class GTSAM_EXPORT MyClass { ... };
GTSAM_EXPORT ReturnType myFunction();

class GTSAM_UNSTABLE_EXPORT MyUnstableClass { ... };
```

Header-only and template code has additional rules. See
[Using-GTSAM-EXPORT.md](Using-GTSAM-EXPORT.md) before adding an export macro.
