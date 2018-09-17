# Vertical Lines Carousel

### Import the component
add to the app.module.ts
```js
import { CarouselLinesHorizontal } from './way/to/path/carousels/carousel-line-horizontal.component';
```

and in the `@NgModule` -> `declarations:`
```ts
...
CarouselLinesHorizontal,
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
    <app-carousel-lines-horizontal [urls]="myUrls"></app-carousel-lines-horizontal>
```

### Costumisation props

 - interval (number): set the interval in milliseconds between change of images (default: 6000)
