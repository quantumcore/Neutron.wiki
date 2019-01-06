# Compiling using Neutron
### Create your C/C++ file and save it wherever you want. 
(For this, I will show messageBox.cpp located [here](https://github.com/Fahad-M/Neutron/blob/master/Samples/messageBox.cpp))

The file I am using only displays a Normal Message box using the Win32Api.

```cpp
// Windows.h Demo.
// This file is to be compiled on Linux
#include <windows.h>

int main()
{
    MessageBoxA(NULL, "Hello, World!", "Neutron", MB_ICONINFORMATION);
    return 0;
}
```

### Compile and Run the File using Neutron 
![Demo](https://i.imgur.com/ejLTfPQ.gif)

**The file compiled will also work on Windows Operating Systems aswell as on your PC with Neutron or Wine.**


