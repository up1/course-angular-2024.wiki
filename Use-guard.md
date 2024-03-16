# Use guard in router
* Public routed
* Protected routed
  * Use guard

## Create guard
* [x] CanActivate
* [ ] CanActivateChild
* [ ] CanDeactivate
* [ ] CanMatch
```
$ng g guard auth
```

## Edit file `auth.guard.ts`

```
import { CanActivateFn, Router } from '@angular/router';
import { StorageService } from './services/storage.service';
import { inject } from '@angular/core';

export const authGuard: CanActivateFn = (route, state) => {
  const router = inject(Router);
    const storageService = inject(StorageService);
    const logged = storageService.isLoggedIn();
    if (logged) {
        // Authorized so return true
        return true;
    }

    // Not logged in , redirect to login page
    router.navigate(['/login'], { queryParams: { returnUrl: state.url } });
    return false;
};

```

## Edit file `app-routing.module.ts`
```
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { RegisterComponent } from '@app/register/register.component';
import { HomeComponent } from '@app/home/home.component';
import { LoginComponent } from '@app/login/login.component';
import { authGuard } from '@app/auth.guard';

const routes: Routes = [
  { path: 'home', component: HomeComponent, canActivate: [authGuard]},
  ...
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```