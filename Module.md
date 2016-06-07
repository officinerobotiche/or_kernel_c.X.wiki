

Define a module, create a new file c with name **foo.c** and add the following lines
```c
// include module
#include <system/modules.h>

#define FOO "FOO"
static string_data_t _MODULE_FOO = {FOO, sizeof(FOO)};

void Foo_Init(void) {
   /// Register module
   hModule_t foo_module = register_module(&_MODULE_FOO);
}
```

Now in your **main.c** file:
```c
#include "foo.h"

void main(void) {
   ...
   ...
   Foo_Init();
   ...
   ...
}
```