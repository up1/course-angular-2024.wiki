# Login page workshop
* Validation
* Call Register API with HTTP Client
* Save data in session storage

## Try by yourself
* Login form
* Validation


## Create login() function in `auth.service.ts`
* Call API POST /login

### Create login() function 
```
login(username: string, password: string): Observable<any> {
    return this.http.post(
      AUTH_API + "/auth/login",
      { username, password },
      httpOptions
    );
  }
```

## Save JWT token in session storage in web browser
* Create service
* Working with session storage or local storage

### Create Storage service
```
$ng g s services/storage
```

### Edit storage.service.ts
* saveUser()
* getUser()
* isLoggedIn()
* clean()

```
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root',
})
export class StorageService {
  public static readonly USER_KEY = 'user-auth';

  clean(): void {
    sessionStorage.clear();
  }

  public saveUser(user: any): void {
    sessionStorage.removeItem(StorageService.USER_KEY);
    sessionStorage.setItem(StorageService.USER_KEY, JSON.stringify(user));
  }

  public getUser(): any {
    const user = sessionStorage.getItem(StorageService.USER_KEY);
    return user ? JSON.parse(user) : null;
  }

  public isLoggedIn(): boolean {
    return sessionStorage.getItem(StorageService.USER_KEY) !== null;
  }
}

```