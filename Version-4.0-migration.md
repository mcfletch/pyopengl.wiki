Migration process for supporting PyOpenGL v4.0:

1. Upgrade Python to 3.9 or later. If using NumPy, upgrade to NumPy 2.0 or later.

2. On Windows, if using GLUT/GLE (ie calling `glutInit()`), `glut` packaging extra must specified in the dependency requirement:

   ```shell
   pip install PyOpenGL[glut]
   ```

3. Ensure the installed `PyOpenGL_accelerate` has the same version as PyOpenGL.

### Other breaking changes

* **Short output arrays are now rejected** before the OpenGL call, and caller-counted input arrays must meet the required size when `ARRAY_SIZE_CHECKING` is enabled.
* **`glGetUniformIndices` has stricter validation:** the names argument is mandatory; passing only an integer count now raises `TypeError`. It additionally accepts the C argument order.
* **GL buffer/image/array calls now expose previously hidden bugs as errors**, rather than memory corruption or incorrect data. This includes shorter-than-required arrays and incorrect GL size calculations.

There are also substantial behavioral changes that may require updates even though they preserve existing APIs:

* Error checking now uses `GL_KHR_debug` where available and each API checks its own errors.
* Entry-point dispatch can be context-specific under the C accelerator.
* ES bindings, wrapper signatures, data types, and array handling have been corrected.
* Windows and OSMesa entry-point resolution has changed, and missing libraries/context/entry points now produce distinct `NullFunctionError` messages.
* NumPy remains optional, but `PyOpenGL_accelerate` provides the C dispatch only on supported CPython platforms.

Ignored configuration flags:

* `FORWARD_COMPATIBLE_ONLY`
* `ALLOW_NUMPY_SCALARS`

Source: [PyOpenGL 4.0 release notes](https://github.com/mcfletch/pyopengl/blob/b97981ae9bf7e3e408deee82381c009d3b6425f8/RELEASE-NOTES-4.0.md)