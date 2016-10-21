# ChaNGa Coding Guidelines
Since ChaNGa is the child of many different projects, developers, teams, and decades of coding, there is not a single, simple coding style which can be enforced, however some basic tips and guidelines should be considered before contributing to ChaNGa.  Here are some coding/style suggestions relevant to ChaNGa.

This guide assumes you know C++ and git.

## Basic guidelines:

1.  Keeping a codebase readable and understandable requires some basic uniformity of style.
2.  Wherever possible, follow coding style already used in ChaNGa
3.  Otherwise, default to using standard coding practices.  A good style guide is the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
4.  Try to code in a way that interfaces well with git.  For using git, GitHub has a nice, short style guide: [GitHub Git Style Guide](https://github.com/agis-/git-style-guide)
5.  Break these rules if it makes sense IF YOU MUST!  When breaking style rules, take a minute and ask yourself if you really need to.

## C++
This is not a comprehensive style guide.  For anything not mentioned here, try the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html).  If you are encountering something not mentioned in either place, take a minute to google best practices for what you are trying to accomplish.

### Macros and Preprocessor directives
Macros and preprocessor directives are used extensively in ChaNGa for 3 reasons:
* To allow modularity: i.e. selecting which physics modules to compile
* As a holdover from old C standards
* Define constants

Macros do have their place, but **wherever possible, macros should be avoided.**  Generally, the only time you should be using macros in ChaNGa is for selecting which physics modules to use.  You can use them for defining constants, but that can usually be accomplished better by putting a `const` into a header, e.g.:
```c++
// This works
#define SQRTPI 1.77245385091
// but this is preferred if possible
const double sqrtpi = 1.77245385091;
```
```c++
#ifdef CUBES
#define CUBE (x) x*x*x
#else
#define CUBE (x) x
#endif
```

## Resources
* [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html)
* [GitHub Git Style Guide](https://github.com/agis-/git-style-guide)
* [Python PEP8 Style Guide](https://www.python.org/dev/peps/pep-0008/)