# Project Style Guide

## Naming
- **Classes/Structs/Types:** PascalCase
- **Local variables:** snake_case
- **Compile time constants:** ALL_CAPS
- **Constants with units:** ALL_CAPS_UNIT
- **Free Functions/Class methods:** camelCase
- **Private member variables:** suffix_
- **Files:** match class name with case, snake_case for utilities
- **Tests:** `tests/test_<header name>.cpp`, following the header's case (e.g. `test_CommandLineParser.cpp`, `test_io_utils.cpp`)
- **Examples:** `examples/example_<header name>.cpp`, following the header's case (e.g. `example_CommandLineParser.cpp`); the CMake target has the same name as the file

## Exceptions
- Prefix exception messages with `Class::method:` for member functions and `function_name:` for free functions
- Use `Class::Class:` for exceptions thrown by constructors

## Documentation
- This project uses **doxygen**
- Doxygen comments are added in header files, only where usage is not self-explanatory
- Use `///` comments; keep each comment in one contiguous block, using an empty `///` line for paragraph breaks (an empty line without `///` ends the block)
- Use `@brief` for a brief description of every class
- Keep headers readable: put only short `@brief`s and essential notes in header comments, and move longer explanations and usage documentation into the example files
- Every class has a compilable example in the `examples/` folder
- Declare the example with `@example example_<header name>.cpp` in the doc block of the example file