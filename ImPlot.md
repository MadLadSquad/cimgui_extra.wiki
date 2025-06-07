The `cimplot.h` and `cimplot.cpp` files provide completely self-contained C bindings for the [implot](https://github.com/epezent/implot) library.

These library differs from all other bindings in this project, as it depends on dear imgui C bindings generated from [dear_bindings](https://github.com/dearimgui/dear_bindings). In fact, these files were generated with some modifications to this exact generator, though a lot of manual modification was needed to get them to a working state.

The library follows the following conventions:

1. Everything in the `ImPlot` namespace is prefixed with `ImPlot_`
1. Functions with default arguments have a minimal version with the same name and a version that's postfixed with `Ex` where one has to fill every property that had a default value in the C API
1. Everything outside the `ImPlot` namespace is named the same as in the C++ implot library. This means that including both libraries will cause redefinition errors.
1. Exporting of symbols is done using the `CIMGUI_API` macro instead of `MLS_EXPORT_LIBRARY`