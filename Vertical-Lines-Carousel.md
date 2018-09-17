# Vertical Lines Carousel

### Import the component
add to the app.module.ts
```js
import { CarouselLinesVertical } from './way/to/path/carousels/carousel-line-vertical.component';
```

and in the `@NgModule` -> `declarations:`
```ts
...
CarouselLinesVertical,
...
```

### Create the Component

**required props:**
 - name: urls
 - type: string[] ( - the urls for images you want to pass into the carousel )

**example:**
 - in the class:
```ts
   urls = ['url1.jpg', 'url2.jpg', 'url3.jpg'];
```
 - in the html:
```jsx
    <app-carousel-lines-vertical [urls]="myUrls"></app-carousel-lines-vertical>
```

### Costumisation props

 - interval (number): set the interval in milliseconds between change of images (default: 6000)
