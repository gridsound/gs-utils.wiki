# Intro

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

# Doc

### `GSUjq` (constructor)

``` js
GSUjq( "div" );         // [ ...document.querySelectorAll( "div" ) ]
GSUjq( elem, "div" );   // [ ...elem.querySelectorAll( "div" ) ]
GSUjq( elem );          // [ elem ]
GSUjq( [ elA, elB ] );  // [ elA, elB ]
GSUjq( "<div>" );       // [ document.createElement( "div" ) ]
```

---------------

### `$size`
``` js
jq.$size(); // return the length of the list.
```

---------------

### `$at`
``` js
jq.$at(  0 ); // return the first DOM element of the list.
jq.$at( -1 ); // return the last one.
```

---------------

### `$each`
``` js
GSUjq( "div" ).$each( ( el, i ) => {} ); // equivalent to document.querySelectorAll( "div" ).forEach( ( el, i ) => {} );
```

---------------

### `$attr`
``` js
jq.$attr( "foo", 21 ); // jq.$each( el => el.setAttribute( "foo", 21 ) );
```
###### `$attr` aliases
``` js
jq.$viewbox( w, h );       // jq.$attr( "viewBox", `0 0 ${w} ${h}` );
jq.$viewbox( x, y, w, h ); // jq.$attr( "viewBox", `${x} ${y} ${w} ${h}` );
```

---------------

### `$trigger`
``` js
jq.$trigger( "click" ); // jq.$each( el => el.click() );
```
###### `$trigger` aliases
``` js
jq.$click();  // jq.$trigger( "click" );
jq.$play();   // jq.$trigger( "play" );
jq.$pause();  // jq.$trigger( "pause" );
```
