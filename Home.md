## Build x86 MinGW OpenCV:
* Install i386 MinGW-w64, see this [tutorial](http://visp-doc.inria.fr/doxygen/visp-3.0.1/tutorial-install-win81-mingw64.html)
* Download page link is [here](http://win-builds.org/doku.php/download_and_installation_from_windows)
* Select i386:

![MinGW-w64 config](https://i.imgur.com/wHsIR9R.png)

* Install CMake x86 version?
* **CMake** > **Configure** > **Specify native compilers**?
* Use C++ compiler: `C:/mingw/bin/i686-w64-mingw32-g++.exe`?
* Add `-m32` in compiler flags and in linker flags?
* See this [post](https://stackoverflow.com/questions/28122457/building-32bit-libraries-opencv#28137743) for reference
* Remove any specifics OpenCV options (Lapack / Intel MKL, CPU optimizations, CUDA, Matlab, ...)
* To build OpenCV 3.3:
  * disable **Precompiled headers**
  * add `#define NO_DSHOW_STRSAFE` before the line : `#include "DShow.h"`, see [here](http://wiki.qt.io/How_to_setup_Qt_and_openCV_on_Windows#OpenCV)
