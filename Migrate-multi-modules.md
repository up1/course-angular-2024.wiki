# Migrate to multi-modules and Lazy loading

## Create project
```
$ng new demo-auth-multi-module --no-standalone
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
$ng generate component product-list --route products --module products.module
$ng generate component product-detail --route products --module products.module
``

### Shared module
```
$ng generate component star --route shared --module shared.module
``