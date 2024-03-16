# Working with Form in Angular

## Create project with module system
```
$ng new demo-auth --no-standalone
$cd demo-auth
```

## Create home and register component
```
$ng g c home
$ng g c register
$ng g c login
```

## Manage routes
```
const routes: Routes = [
  { path: 'home', component: HomeComponent },
  { path: 'register', component: RegisterComponent },
  { path: 'login', component: LoginComponent },
  { path: '', redirectTo: 'home', pathMatch: 'full' }
];
```