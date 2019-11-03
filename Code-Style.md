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