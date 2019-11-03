# Code Style
### NULL vs nullptr

Please use nullptr instead of NULL. NULL must not be defined in every toolchain!

### headers: pragma once

Please **don't** use:
```
#ifndef STATICINJECTOR_IBINARY_H
#define STATICINJECTOR_IBINARY_H
[...]
#endif //STATICINJECTOR_IBINARY_H
```

instead use:

`#pragma once`

### Class members
Please name your class members like this:
`_my_string`

other example:

```
class Test {
[...]
private:
  std::string _my_string;
}
```

# Includes

## Include style

Please include headers from project files in this style:

`#include "myProject/test.h"`

headers from system or other libraries:

`#include <string>`

GTest needs to divide them.

## Include paths

Please use in exported headers only headers also exported. If not, users cannot build their project due to undefined header files!

Include internal headers in cpp or internal header files only!