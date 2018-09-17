### Import the component
add to the app.module.ts
```js
import { CarouselBookComponent } from './way/to/path/carousels/carousel-book.component';
```

and in the `@NgModule` -> `declarations:`
```ts
...
CarouselBookComponent,
...
```

### Create the Component

required props:
 - name: urls
 - type: string[] ( - the urls for images you want to pass into the carousel )

example:
 - in the class:
```ts
   urls = ['url1.jpg', 'url2.jpg', 'url3.jpg'];
```
```jsx
    <app-carousel-book [urls]="myUrls"></app-carousel-book>
```

### Costumisation props

 - interval (number): set the interval in milliseconds between change of images (default: 6000)
