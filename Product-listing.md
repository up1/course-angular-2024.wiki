# Workshop with product listing and detail
* Communication between components
  * [x] With Router
  * [ ] Parent to Child via Input
  * [ ] Child to Parent via Output and EventEmitter
  * [ ] Shared Service


## Create product listing component
```
$ng g c product-list
```

### Edit HTML
* Product listing with bootstrap

```
<div class="container">
    <div class="row">
        <div class="col-12">
            <h1>Product List</h1>
            <div class="row">
                <div class="col-12 col-sm-6 col-md-4 col-lg-3 mb-1" *ngFor="let product of products">
                    <div class="card">
                        <div class="card-header">
                            <h5 class="card-title">{{ product.name }}</h5>
                            <h6 class="card-subtitle mb-2 text-muted">
                                <strong>Price: {{ product.price }} $</strong>
                            </h6>
                        </div>
                        <img class="card-img-top" src="{{ product.image }}" />
                        <div class="card-body">
                            <a
                                class="btn btn-primary"
                                [routerLink]="['/products', product.id]"
                                >View details</a
                            >
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</div>
```

### Use Router Link for product detail (/products/:id)
```
<a
class="btn btn-primary"
[routerLink]="['/products', product.id]">View details</a
```

### Edit component class
* Mock data for testing

```
import { Component } from "@angular/core";

@Component({
  selector: "app-product-list",
  templateUrl: "./product-list.component.html",
  styleUrl: "./product-list.component.css",
})
export class ProductListComponent {
  products= [
    {
      id: 1,
      name: "Phone XL",
      price: 799,
      description: "A large phone with one of the best screens",
      image: "https://via.placeholder.com/150",
    },
    {
      id: 2,
      name: "Phone Mini",
      price: 699,
      description: "A great phone with one of the best cameras",
      image: "https://via.placeholder.com/150",
    },
    {
      id: 3,
      name: "Phone Standard",
      price: 299,
      description: "",
      image: "https://via.placeholder.com/150",
    },
    {
      id: 4,
      name: "Phone Special",
      price: 999,
      description: "A special phone with a special price",
      image: "https://via.placeholder.com/150",
    },
    {
      id: 5,
      name: "Phone Unique",
      price: 199,
      description: "A unique",
      image: "https://via.placeholder.com/150",
    },
    {
      id: 6,
      name: "Phone Special",
      price: 999,
      description: "A special phone with a special price",
      image: "https://via.placeholder.com/150",
    },
    {
      id: 7,
      name: "Phone Unique",
      price: 199,
      description: "A unique phone with a unique price",
      image: "https://via.placeholder.com/150",
    }
  ];
}
```

## Create product detail component
```
$ng g c product-detail
```

### Edit HTML
```
```

### Edit Component class
```
```

### Add router to `/products/:id` in file `app-routing.module.ts`
```
const routes: Routes = [
  ...
  { path: 'products', component: ProductListComponent },
  { path: 'products/:id', component: ProductDetailComponent },
  ...
];
```


