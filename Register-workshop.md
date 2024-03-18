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
* [Angular router](https://angular.io/guide/routing-overview)
```
const routes: Routes = [
  { path: 'home', component: HomeComponent },
  { path: 'register', component: RegisterComponent },
  { path: 'login', component: LoginComponent },
  { path: '**', redirectTo: 'home', pathMatch: 'full' }
];
```



## Edit HTML of app compoennt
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

## Create register form
HTML
```
<div class="col-md-12">
    <div class="card card-container">
      <img
        id="profile-img"
        src="//ssl.gstatic.com/accounts/ui/avatar_2x.png"
        class="profile-img-card"
      />
      <form
        name="form"
        novalidate
      >
        <div class="form-group">
          <label for="username">Username</label>
          <input
            type="text"
            class="form-control"
            name="username"
            required
            minlength="3"
            maxlength="20"
          />
        </div>
        <div class="form-group">
          <label for="email">Email</label>
          <input
            type="email"
            class="form-control"
            name="email"
            required
            email
          />
        </div>
        <div class="form-group">
          <label for="password">Password</label>
          <input
            type="password"
            class="form-control"
            name="password"
            required
            minlength="6"
          />
        </div>
        <div class="form-group">
          <button class="btn btn-primary btn-block align-right">Sign Up</button>
        </div>
      </form>
    </div>
  </div>
```

CSS
```
label {
    display: block;
    margin-top: 10px;
  }
  
  .card-container.card {
    max-width: 300px !important;
    padding: 30px 30px;
  }
  
  .card {
    background-color: #f7f7f7;
    padding: 20px 25px 30px;
    margin: 0 auto 25px;
    margin-top: 50px;
    -moz-border-radius: 2px;
    -webkit-border-radius: 2px;
    border-radius: 2px;
    -moz-box-shadow: 0px 2px 2px rgba(0, 0, 0, 0.3);
    -webkit-box-shadow: 0px 2px 2px rgba(0, 0, 0, 0.3);
    box-shadow: 0px 2px 2px rgba(0, 0, 0, 0.3);
  }
  
  .profile-img-card {
    width: 96px;
    height: 96px;
    margin: 0 auto 10px;
    display: block;
    -moz-border-radius: 50%;
    -webkit-border-radius: 50%;
    border-radius: 50%;
  }

  .btn {
    margin-top: 20px; /* Adjust the value as needed */
   }
   .align-right {
    float: right;
}
```

## Create login form
```
<div class="col-md-12">
    <div class="card card-container">
      <img
        id="profile-img"
        src="//ssl.gstatic.com/accounts/ui/avatar_2x.png"
        class="profile-img-card"
      />
      <form
        name="form"
        novalidate
      >
        <div class="form-group">
          <label for="username">Username</label>
          <input
            type="text"
            class="form-control"
            name="username"
            required
          />
        </div>
        <div class="form-group">
          <label for="password">Password</label>
          <input
            type="password"
            class="form-control"
            name="password"
            required
            minlength="6"
          />
        </div>
        <div class="form-group">
          <button class="btn btn-primary btn-block align-right">Login</button>
        </div>
      </form>
    </div>
  </div>
```

## Working with register
* Angular form
* Validation
* Call Register API with HTTP Client

### Add angular form in module `app.module.ts`
```
import { FormsModule } from '@angular/forms';

@NgModule({
  declarations: [
    ...
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    FormsModule,
  ],
  providers: [],
  bootstrap: [AppComponent]
})
```

### Mapping inputs in form with data model in component
Create data model in component
```
export class RegisterComponent {
  form: any = {
    username: null,
    email: null,
    password: null
  };

  onSubmit() {
    const { username, email, password } = this.form;

    console.log('Username:', username);
    console.log('Email:', email);
    console.log('Password:', password);
  }
}
```

Binding form in HTML to data model
```
<form
        name="form"
        novalidate
        (ngSubmit)="onSubmit()"
      >
        <div class="form-group">
          <label for="username">Username</label>
          <input
            type="text"
            class="form-control"
            name="username"
            required
            minlength="3"
            maxlength="20"
            [(ngModel)]="form.username"
          />
        </div>
        <div class="form-group">
          <label for="email">Email</label>
          <input
            type="email"
            class="form-control"
            name="email"
            required
            email
            [(ngModel)]="form.email"
          />
        </div>
        <div class="form-group">
          <label for="password">Password</label>
          <input
            type="password"
            class="form-control"
            name="password"
            required
            minlength="6"
            [(ngModel)]="form.password"
          />
        </div>
        <div class="form-group">
          <button class="btn btn-primary btn-block align-right">Sign Up</button>
        </div>
      </form>
```
### [Validate data in form](https://angular.io/guide/form-validation)
* Username
* Email 
* Password

Example of Test cases
| Username    | Expected error message |
| --------    | ------- |
| Empty/Blank| Username is required    |
| so   | Username must be at least 3 characters     |
| 12345678901234567899111    | Username must be at most 20 characters    |

Edit HTML to validate form
```
<form>
...
#f="ngForm"
(ngSubmit)="f.form.valid && onSubmit()"

<input
    id="username"
    name="username"
    required
    minlength="3"
    maxlength="20"
    [(ngModel)]="form.username"
    #username="ngModel"
    [ngClass]="{ 'is-invalid': f.submitted && username.invalid }"
  />

#email="ngModel"
[ngClass]="{ 'is-invalid': f.submitted && email.invalid }"

#password="ngModel"
[ngClass]="{ 'is-invalid': f.submitted && password.invalid }"
```

### Show error message in HTML
Username
```
@if (username.errors && f.submitted) {
  <div class="invalid-feedback">
    @if (username.errors['required']) {
    <div>Username is required</div>
    }
    @if (username.errors['minlength']) {
    <div>Username must be at least 3 characters</div>
    }
    @if (username.errors['maxlength']) {
    <div>Username must be at most 20 characters</div>
    }
  </div>
}
```

Email
```
@if (email.errors && f.submitted) {
  <div class="invalid-feedback">
    @if (email.errors['required']) {
    <div>Email is required</div>
    }
    @if (email.errors['email']) {
    <div>Email must be a valid email address</div>
    }
  </div>
}
```

## Refactor to validator component to show error message
* Easy to maintain

```
$ng g c validation-error
```
Component class
```
import { Component, Input } from '@angular/core';
import { NgModel } from '@angular/forms';

@Component({
  selector: 'app-validation-error',
  templateUrl: './validation-error.component.html',
  styleUrl: './validation-error.component.css'
})
export class ValidationErrorComponent {
  @Input() control!: NgModel;
  @Input() messages: { [key: string]: string } = {};
  @Input() submitted: boolean = false;
}

```

HTML
```
<div *ngIf="control?.errors && submitted">
  <div>
    <div *ngIf="control.errors?.['required']">{{messages['required']}}</div>
    <div *ngIf="control.errors?.['minlength']">{{messages['minlength']}}</div>
    <div *ngIf="control.errors?.['maxlength']">{{messages['maxlength']}}</div>
    <div *ngIf="control.errors?.['email']">{{messages['email']}}</div>
  </div>
</div>
```

Try to use from Register template (HTML)
```
<app-validation-error class="invalid-feedback" 
    [control]="username" 
    [messages]="{ 
      required: 'Username is required', 
      minlength: 'Username must be at least 3 characters', 
      maxlength: 'Username must be at most 20 characters' }" 
    [submitted]="f.submitted">
</app-validation-error>

<app-validation-error class="invalid-feedback" 
  [control]="email" 
  [messages]="{ 
    required: 'Email is required', 
    email: 'Email must be a valid email address' }" 
  [submitted]="f.submitted">
</app-validation-error>
```

### Testing your application ?
* [Angular testing](https://angular.io/guide/testing)
```
$ng test

$ng test --no-watch --no-progress --browsers=ChromeHeadless
```

## Use others tools
* Cypress
* Playwright

## Call register api to create user information
* Use HTTP client
  * Service and Dependency Injection
  * Interceptor
  * Error handling

### Create auth service
```
$ng g s services/auth
```

File auth.service.ts
```
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class AuthService {

  constructor() { }
}
```

## Call Auth API with Http Client
* https://dummyjson.com/docs/auth

```
import { HttpClient, HttpHeaders } from "@angular/common/http";
import { Injectable } from "@angular/core";
import { Observable } from "rxjs";

const AUTH_API = "https://dummyjson.com";
const httpOptions = {
  headers: new HttpHeaders({ "Content-Type": "application/json" }),
};

@Injectable({
  providedIn: "root",
})
export class AuthService {
  constructor(private http: HttpClient) {}

  register(username: string, email: string, password: string): Observable<any> {
    return this.http.post(
      AUTH_API + '/auth/signup',
      {
        username,
        email,
        password,
      },
      httpOptions
    );
  }
}

```

Try to testing
```
$ng test
```

Fix your test :: add HtppClient provider
```
import { TestBed } from '@angular/core/testing';

import { AuthService } from './auth.service';
import { HttpClient } from '@angular/common/http';

describe('AuthService', () => {
  let service: AuthService;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        {
          provide: HttpClient,
          useValue: {
            post: () => {},
          },
        },
      ],
    });
    service = TestBed.inject(AuthService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });
});
```

### Call register() of service from register component
* Subscribe
```
export class RegisterComponent {
  form: any = {
    username: null,
    email: null,
    password: null
  };

  constructor(private authService: AuthService) {}

  onSubmit() {
    const { username, email, password } = this.form;

    console.log('Username:', username);
    console.log('Email:', email);
    console.log('Password:', password);

    this.authService.register(username, email, password).subscribe({
      next: data => {
        console.log(data);
      },
      error: err => {
        console.error(err);
      }
    });
  }
}
```

Add `HttpClientModule` in app.module.ts
```
@NgModule({
  declarations: [
    AppComponent,
    ...
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    FormsModule,
    HttpClientModule,
  ],
  providers: [],
  bootstrap: [AppComponent]
})
```

### Handle error from API
* Failure case
* Timeout

Create Error Dialog component
* use [Angular Material](https://material.angular.io/components/dialog/overview)

```
$ng add @angular/material
```

Add `MatDialogModule` to app.module.ts
```
import { MatDialogModule } from '@angular/material/dialog';

imports: [
    BrowserModule,
    AppRoutingModule,
    FormsModule,
    HttpClientModule,
    MatDialogModule
  ],
```

Create Error dialog component
```
$ng g c error-dialog
```

Edit HTML file
```
<h2 mat-dialog-title>Error</h2>
<div mat-dialog-content>
  <p>{{data.message}}</p>
</div>
<div mat-dialog-actions align="center">
  <button mat-button mat-dialog-close>Close</button>
</div>
```

Edit component class
```
import { Component, Inject } from '@angular/core';
import { MAT_DIALOG_DATA } from '@angular/material/dialog';

@Component({
  selector: 'app-error-dialog',
  templateUrl: './error-dialog.component.html',
  styleUrl: './error-dialog.component.css'
})
export class ErrorDialogComponent {
  constructor(@Inject(MAT_DIALOG_DATA) public data: { message: string }) { }
}
```

Try to test
```
$npm test
```

Fix test
```
import { MAT_DIALOG_DATA, MatDialogModule } from '@angular/material/dialog';
import { InjectionToken } from '@angular/core';

describe('ErrorDialogComponent', () => {
  let component: ErrorDialogComponent;
  let fixture: ComponentFixture<ErrorDialogComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ErrorDialogComponent],
      imports: [MatDialogModule],
      providers: [
        { provide: MAT_DIALOG_DATA, useValue: {} },
        { provide: InjectionToken, useValue: {} }
      ]
    })
    .compileComponents();
    
    fixture = TestBed.createComponent(ErrorDialogComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});
```

## >> Next [Working with Login](Login-workshop)
