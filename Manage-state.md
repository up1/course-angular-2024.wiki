# Manage state in your app
  * Component State
  * Services and RxJS
  * NgRx Store
  * Angular Signal

## Component State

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

## Services and RxJS


## NgRx Store


## Angular Signal