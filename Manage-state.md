# Manage state in your app
  * Component State
  * Services and RxJS
  * [Angular Signal](https://angular.io/guide/signals)
  * [NgRx Store](https://ngrx.io/)

## 1. Component State

### Component 1
```
import { Component } from "@angular/core";
import { RouterOutlet } from "@angular/router";
import { AppChildComponent } from "./child/child.component";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [RouterOutlet, AppChildComponent],
  template: `
    <h1>{{ title }}</h1>
    <app-child
      [messages]="allMessages"
      (updateMessage)="updateMessage($event)"
    ></app-child>
  `,
})
export class AppComponent {
  title = "Component 1";
  message = "Hello from Component 1!";

  allMessages: string[] = [];

  updateMessage(newMessage: string) {
    console.log("Receive new message = ", newMessage)
    this.message = newMessage
    this.allMessages.push(newMessage);
    console.log("All messages = ", this.allMessages)
  }
}
```

### Component 2
```
import { CommonModule, NgFor } from "@angular/common";
import { Component, EventEmitter, Input, Output } from "@angular/core";

@Component({
  selector: "app-child",
  standalone: true,
  imports: [CommonModule, NgFor],
  template: `
    <div *ngFor="let m of messages">
      <li>{{ m }}</li>
    </div>
    <input type="text" #data />
    <button (click)="addNewMessage(data.value); data.value = ''">Update</button>
  `,
})
export class AppChildComponent {
  @Input() messages: string[] = [];
  @Output() updateMessage = new EventEmitter<string>();

  addNewMessage(newMessage: string) {
    this.updateMessage.emit(newMessage);
  }
}
```

## 2. Services and RxJS

### Create Data service
```
$ng g service data
```
Edit file data.service.ts
```
import { Injectable } from '@angular/core';
import { BehaviorSubject } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class DataService {

  private messageSubject = new BehaviorSubject<string[]>([]);
  messages$ = this.messageSubject.asObservable();

  addNewMessage(newMessage: string) {
    this.messageSubject.next([...this.messageSubject.value, newMessage]);
  }
}

```

### Create parent component
* Get data from data service

```
import { Component } from '@angular/core';
import { DataService } from '../data.service';
import { CommonModule, NgFor } from '@angular/common';

@Component({
  selector: 'app-parent',
  standalone: true,
  imports: [CommonModule, NgFor],
  template: `
    <div *ngFor="let m of messages">
      <li>{{ m }}</li>
    </div>
  `,
})
export class ParentComponent {
  messages: string[] = [];
  constructor(private dataService: DataService) {
    this.dataService.messages$.subscribe((newMessage) => {
      this.messages = newMessage;
    });
  }
}
```

### Create child component
* Add new data

```
import { CommonModule, NgFor } from "@angular/common";
import { Component, EventEmitter, Input, Output } from "@angular/core";
import { DataService } from "../data.service";

@Component({
  selector: "app-child",
  standalone: true,
  imports: [CommonModule, NgFor],
  template: `
    <input type="text" #data />
    <button (click)="addNewMessage(data.value); data.value = ''">Update</button>
  `,
})
export class AppChildComponent {
  constructor(private dataService: DataService) {}
  
  addNewMessage(newMessage: string) {
    this.dataService.addNewMessage(newMessage);
  }
}
```

### Update app component
```
import { Component } from "@angular/core";
import { RouterLink, RouterOutlet } from "@angular/router";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [RouterOutlet, RouterLink],
  template: `
    <div>
      <a [routerLink]="['/parent']">Parent</a> | <a [routerLink]="['/child']">Child</a>
    </div>
    <router-outlet></router-outlet>
  `,
})
export class AppComponent {
}
```

### Update app router
```
import { Routes } from '@angular/router';
import { AppChildComponent } from './child/child.component';
import { ParentComponent } from './parent/parent.component';

export const routes: Routes = [
    { path: 'parent', component: ParentComponent },
    { path: 'child', component: AppChildComponent },
];
```
## 3. Angular Signal

### Create data service with signal
```
import { Injectable, signal } from '@angular/core';
import { Data } from './data';

@Injectable({
  providedIn: 'root'
})
export class DataService {

  data = signal<Data>({
    messages: []
  });

  addNewMessage(newMessage: string) {
    this.data.update((d) => {
      d.messages.push(newMessage);
      return d;
    });
  }
}
```

### Create data model class
```
export class Data {
    messages: string[] = [];
}
```

### Create parent component
* Get data from data service
```
import { Component } from '@angular/core';
import { DataService } from '../data.service';
import { CommonModule, NgFor } from '@angular/common';

@Component({
  selector: 'app-parent',
  standalone: true,
  imports: [CommonModule, NgFor],
  template: `
    <div *ngFor="let m of messages">
      <li>{{ m }}</li>
    </div>
  `,
})
export class ParentComponent {
  messages: string[] = [];
  constructor(private dataService: DataService) {
    this.messages = this.dataService.data().messages;
  }
}
```

### Create child component
* Add new data

```
import { CommonModule, NgFor } from "@angular/common";
import { Component, EventEmitter, Input, Output } from "@angular/core";
import { DataService } from "../data.service";

@Component({
  selector: "app-child",
  standalone: true,
  imports: [CommonModule, NgFor],
  template: `
    <input type="text" #data />
    <button (click)="addNewMessage(data.value); data.value = ''">Update</button>
  `,
})
export class AppChildComponent {
  constructor(private dataService: DataService) {}
  
  addNewMessage(newMessage: string) {
    this.dataService.addNewMessage(newMessage);
  }
}
```

## 4. NgRx Store
* Unidirectional data flow
* Centralized store

### Install NgRx
```
$ng add @ngrx/store@latest
```



