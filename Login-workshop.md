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