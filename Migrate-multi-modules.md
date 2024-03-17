# Migrate to multi-modules and Lazy loading

## Create project
```
$ng new demo-auth-multi-module --no-standalone
```

Install packages
```
$ng add @angular/material
```

## Create modules into app module
```
$ng generate module products --route products --module app.module
$ng generate module shared --route shared --module app.module
```

## Create component in each module

### App module
```
$ng generate component home

$ng generate component --flat auth/login
$ng generate component --flat auth/register
``

### Products module
```
$ng generate component product-list --module products
$ng generate component product-detail --module products
``

### Shared module
```
$ng generate component shared/star --module shared
$ng generate component shared/validation-error  --module shared
``

### Services, Models and Environments
```
$ng g s services/auth
$ng g s services/storage

$ng g class models/user-form

$ng g environments
```