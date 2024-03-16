## Problem
```
import { AuthService } from '../services/auth.service';
```

## Solution
Config in file `tsconfig.json`

```
{
  ...
  "compilerOptions": {

    "baseUrl": "./",
    "paths": {
      "@app/*": [
        "src/app/*"
      ],
      "@environments/*": [
        "src/environments/*"
      ]
    },
...
```

Try to change import style
```
import { AuthService } from '@app/services/auth.service';
import { StorageService } from '@app/services/storage.service';
```
