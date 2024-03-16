## Hard code in service !!
```
const AUTH_API = "https://dummyjson.com";
```

## Solution :: Use environment

Create environment
```
$ng g environments
```
* src/environments/environment.ts
* src/environments/environment.development.ts

Edit file `src/environments/environment.ts` and `src/environments/environment.development`
```
export const environment = {
    AUTH_API: 'https://dummyjson.com'
};
```

Edit file auth service
```
import { environment } from '@environments/environment';

environment.AUTH_API
```

