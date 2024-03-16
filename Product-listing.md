# Workshop with product listing and detail
* Communication between components
  * [x] With Router
  * [x] Parent to Child via Input
  * [x] Child to Parent via Output and EventEmitter
  * [ ] Shared Service
* [Pipe](https://angular.io/guide/pipes) to transform data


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
<p *ngIf="product">
<div class='card product-card'>
    <div class='card-header'>
        {{product.name}}
    </div>

    <div class='card-body' *ngIf='product'>
        <div class='row'>
            <div class='col-md-8'>
                <div class='row'>
                    <div class='col-md-4'>Name:</div>
                    <div class='col-md-8'>{{product.name}}</div>
                </div>
                <div class='row'>
                    <div class='col-md-4'>Code:</div>
                    <div class='col-md-8'>{{product.productCode | lowercase}}</div>
                    <!-- <div class='col-md-8'>{{product.productCode | lowercase | convertToSpaces: '-'}}</div> -->
                </div>
                <div class='row'>
                    <div class='col-md-4'>Description:</div>
                    <div class='col-md-8'>{{product.description}}</div>
                </div>
                <div class='row'>
                    <div class='col-md-4'>Availability:</div>
                    <div class='col-md-8'>{{product.releaseDate}}</div>
                </div>
                <div class='row'>
                    <div class='col-md-4'>Price:</div>
                    <div class='col-md-8'>{{product.price|currency:'USD':'symbol'}}</div>
                </div>
                <div class='row'>
                    <div class='col-md-4'>5 Star Rating:</div>
                    <div class='col-md-8'>
                        
                    </div>
                </div>
            </div>

            <div class='col-md-4'>
                <img class='center-block img-responsive' [style.width.px]='200' [style.margin.px]='2'
                    [src]='product.image' [title]='product.name'>
            </div>
        </div>
    </div>

    <div class='card-footer'>
        <button class='btn btn-outline-secondary' style='width:80px' (click)='onBack()'>
            <i class='fa fa-chevron-left'></i> Back
        </button>
    </div>
</div>
```

### Edit Component class
```
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';

@Component({
  selector: 'app-product-detail',
  templateUrl: './product-detail.component.html',
  styleUrl: './product-detail.component.css'
})
export class ProductDetailComponent implements OnInit {

  constructor(private router: Router, private route: ActivatedRoute,) { }

  product= {
    id: 1,
    productCode: 'P-001',
    name: 'Phone XL',
    price: 799,
    brand: 'Apple',
    releaseDate: 'March 19, 2023',
    description: 'A large phone with one of the best screens',
    sku: 'N/A',
    image: 'https://via.placeholder.com/150',
    images: [
      {
        url: 'https://via.placeholder.com/150',
        description: 'Phone XL'
      },
      {
        url: 'https://via.placeholder.com/150',
        description: 'Phone XL'
      }
    ]
  };

  ngOnInit(): void {
    const id = Number(this.route.snapshot.paramMap.get('id'));
    console.log('Product ID:', id);
    if (id) {
      this.getProduct(id);
    }
  }

  getProduct(id: number): void {
    // TODO :: Call the API to get the product details
  }

  onBack() {
    this.router.navigate(['/products']);
  }

}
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

### Testing
```
$npm test
```

## Working with pipe
* Build-in pipe
* Custom pipe

### Create new pipe
* Convert `-` to space bar
```
$ng g pipe shared/convert-to-spaces 
```

### Edit file `convert-to-spaces.pipe.ts`
```
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({
  name: 'convertToSpaces'
})
export class ConvertToSpacesPipe implements PipeTransform {

  transform(value: string, character: string): string {
    return value.replace(character, ' ');
  }

}
```

### Use in HTML of product detail
* Lowercase
* P-001 => P 001

```
<div class='col-md-8'>{{product.productCode | lowercase | convertToSpaces: '-'}}</div>
```

### Try to test
```
$npm test
```

Fix test case
```
import { ComponentFixture, TestBed } from '@angular/core/testing';

import { ProductDetailComponent } from './product-detail.component';
import { ActivatedRoute } from '@angular/router';
import { ConvertToSpacesPipe } from '@app/shared/convert-to-spaces.pipe';

describe('ProductDetailComponent', () => {
  let component: ProductDetailComponent;
  let fixture: ComponentFixture<ProductDetailComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ProductDetailComponent, ConvertToSpacesPipe],
      // add provider with ActivatedRoute
      providers: [
        {
          provide: ActivatedRoute,
          useValue: {
            snapshot: {
              paramMap: {
                get: () => '1'
              }
            }
          }
        }
      ]
    })
    .compileComponents();
    
    fixture = TestBed.createComponent(ProductDetailComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });
});

```

## Add star to product detail
* Create shared/star component
  * Show data
  * Change data
* User Input, Output and EventEmitter


### Create shared/star component
```
$ng g component shared/star
```

### Add link of google font in `index.html`
```
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.15.3/css/all.min.css">
```

### Edit HTML
```
<div class="crop"
     [style.width.px]="cropWidth"
     [title]="rating"
     (click)='onClick()'>
  <div style="width: 80px">
    <span class="fa fa-star"></span>
    <span class="fa fa-star"></span>
    <span class="fa fa-star"></span>
    <span class="fa fa-star"></span>
    <span class="fa fa-star"></span>
  </div>
</div>
```

### Edit CSS
```
.crop {
    overflow: hidden;
}

div {
    cursor: pointer;
}
```

### Edit component class
* Input
* Output and EventEmitter
```
import {
  Component,
  EventEmitter,
  Input,
  OnChanges,
  Output,
} from '@angular/core';

@Component({
  selector: 'app-star',
  templateUrl: './star.component.html',
  styleUrl: './star.component.css',
})
export class StarComponent implements OnChanges {
  @Input() rating = 0;
  cropWidth = 80;
  @Output() ratingClicked: EventEmitter<string> = new EventEmitter<string>();

  ngOnChanges(): void {
    this.cropWidth = (this.rating * 80) / 5;
  }

  onClick(): void {
    this.ratingClicked.emit(`The rating ${this.rating} was clicked!`);
  }
}
```

## Update product detail component

### Add new method to receive message from star component
```
onRatingClicked(message: string) {
    console.log("Received rating clicked message: ", message);
}
```

### In HTML, try to use star component
```
<div class='row'>
    <div class='col-md-4'>5 Star Rating:</div>
    <div class='col-md-8'>
        <app-star [rating]='product.rating' (ratingClicked)='onRatingClicked($event)'></app-star>
    </div>
</div>
```

## Try by yourself
* Call data from [APIs](https://dummyjson.com/docs/products)
  * Get all product
  * Get product detail