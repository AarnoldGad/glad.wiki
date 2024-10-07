## glad2

Glad is a multi-language GL/GLES/EGL/GLX/VK/WGL Loader-Generator based on the official specifications.

### Getting started

The simplest way to get started is to use the [online generator for glad2](https://gen.glad.sh/) to generate the files you need.

Some languages are only available in the [glad1 generator](https://glad.dav1d.de/).

You can also install [glad2](https://pypi.org/project/glad2/) locally with python using `pip install glad2`,
and generate the files you need from the command line using `glad (...)` or `python -m glad (...)`.

### Plugins

By default, glad can generate files for C/C++ and Rust, but
community-maintained [plugins](Extending-Glad) can be installed to add support for other
languages. They can be installed as python packages using pip and will
automatically be detected when invoking `glad` on the command line.

Glad plugins maintained by the community:
 - [glad-fortran](https://github.com/AarnoldGad/glad-fortran)

