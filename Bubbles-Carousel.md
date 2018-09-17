### Import the component
add to the app.module.ts
```js
import { CarouselBubbles } from './way/to/path/carousels/carousel-bubbles.component';
```

and in the `@NgModule` -> `declarations:`
```ts
...
CarouselBubbles,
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
    <app-carousel-bubbles [urls]="myUrls"></app-carousel-bubbles>
```

### Costumisation props

 - interval (number): set the interval in milliseconds between change of images (default: 7000)
