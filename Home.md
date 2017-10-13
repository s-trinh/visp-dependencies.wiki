## Build x86 MinGW OpenCV:
* <del>Install i386 MinGW-w64, see this [tutorial](http://visp-doc.inria.fr/doxygen/visp-3.0.1/tutorial-install-win81-mingw64.html)</del>
* <del>Download page link is [here](http://win-builds.org/doku.php/download_and_installation_from_windows)</del>
* <del>Select i386:</del>

![MinGW-w64 config](https://i.imgur.com/wHsIR9R.png)

* <del>Install CMake x86 version?</del>
* <del>**CMake** > **Configure** > **Specify native compilers**?</del>
* <del>Use C++ compiler: `C:/mingw/bin/i686-w64-mingw32-g++.exe`?</del>
* <del>Add `-m32` in compiler flags and in linker flags?</del>
* <del>See this [post](https://stackoverflow.com/questions/28122457/building-32bit-libraries-opencv#28137743) for reference</del>
* <del>Remove any specifics OpenCV options (Lapack / Intel MKL, CPU optimizations, CUDA, Matlab, ...)</del>
* <del>To build OpenCV 3.3:</del>
  * <del>disable **Precompiled headers**</del>
  * <del>add `#define NO_DSHOW_STRSAFE` before the line : `#include "DShow.h"`, see [here](http://wiki.qt.io/How_to_setup_Qt_and_openCV_on_Windows#OpenCV)</del>
