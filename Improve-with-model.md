## Problem in Component
```
export class RegisterComponent {
  form: any = {
    username: null,
    email: null,
    password: null
  };
```
* Any type is very bad practice for team !!

## Solution :: try to use model
```
$ng g class models/user-form
```

Edit file `user-form.ts`
```
export class UserForm {
  username: string | null;
  email: string | null;
  password: string | null;

  constructor() {
    this.username = null;
    this.email = null;
    this.password = null;
  }
}
```

Edit component
```
import { UserForm } from '@app/models/user-form';

form: UserForm = new UserForm();
```