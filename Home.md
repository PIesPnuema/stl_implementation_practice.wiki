### Welcome to the stl_implementation_practice wiki!

You are much better off using the C++ standard [containers](https://cplusplus.com/reference/stl/). This library is more to learn about how they may have or have defined the containers without all the redirection and allocation specific code found in the stl_vector.h file.

### How to use:
We will use "stl_implementation_practice/include/Vector.h" for the examples below. Change the /Vector.h to the container inside "stl_implementation_practice/include" you wish to use.

----
#### 1. DOWNLOAD
You an download from [this](https://github.com/PIesPnuema/stl_implemetation_practice) page or you can clone via the following.
```shell
git clone https://github.com/PIesPnuema/stl_implemetation_practice.git
```
----
#### 2. CONFIGURE PATH 
##### option 1: Add PATH to .bashrc
Configure your PATH so the program that calls it can find the "stl_implementation_practice/include/Vector.h" file (This assumes you know how). 

After configuring your path include this line inside your program. 
```cpp
#include "stl_implementation_practice/include/Vector.h"
```

##### option 2: Add directly to project
include the header files inside your projects library files. 
- absolute path
```cpp
#include "home/username/path/to/directory/stl_implementation_practice/include/Vector.h"
```
- relative path if included in project
```cpp
#include "./Your_include_dir/Vector.h"
```
----
 
3. Remember to use namespace 