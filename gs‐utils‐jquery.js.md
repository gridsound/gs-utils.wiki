This file contains a little re-implementation of the famous [jQuery](https://github.com/jquery) library. The goal is to have the same *function chaining* and an elegant way to manipulate a single DOM element or an entire list at the same time.

For example:

``` js
// Native JS
element.querySelectorAll( ".clazz" ).forEach( el => {
    el.setAttribute( "foo", 21 );
    el.addEventListener( "click", () => {} );
} );
```

``` js
// jQuery mindset
GSUjq( element, ".clazz" )
    .$attr( "foo", 21 )
    .$on( "click", () => {} );
```
