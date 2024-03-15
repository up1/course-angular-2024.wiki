# First angular project
## 1. Create components
* login
* user


## 2. Config routing of project
File app.routes.ts
```
import { Routes } from '@angular/router';
import { LoginComponent } from './login/login.component';
import { UserComponent } from './user/user.component';

export const routes: Routes = [
    { path: 'login', component: LoginComponent },
    { path: 'user', component: UserComponent },
];
```


## 3. Navigation bar of App component

File app.component.html
```
<!-- nav -->
<nav class="navbar navbar-expand navbar-dark bg-dark px-3">
  <div class="navbar-nav">
      <a class="nav-item nav-link" href="/">Home</a>
      <a class="nav-item nav-link" href="/login">Login</a>
      <a class="nav-item nav-link" href="/user">Users</a>
      <button class="btn btn-link nav-item nav-link">Logout</button>
  </div>
</nav>

<!-- main app container -->
<div class="container">
  <router-outlet></router-outlet>
</div>
```