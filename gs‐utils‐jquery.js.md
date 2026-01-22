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

``` js

// The different constructors

GSUjq( "div" );         // [ ...document.querySelectorAll( "div" ) ]
GSUjq( elem, "div" );   // [ ...elem.querySelectorAll( "div" ) ]
GSUjq( elem );          // [ elem ]
GSUjq( [ elA, elB ] );  // [ elA, elB ]
GSUjq( "<div>" );       // [ document.createElement( "div" ) ]

// ........................

const jq = GSUjq( "div" );
const nl = document.querySelectorAll( "div" );

jq.$size();                  // get the length of the list.
jq.$get(  0 );               // get the first DOM element of the list.
jq.$get( -1 );               // get the last one.
jq.$at( n );                 // equals to GSUjq( jq.$get( n ) )
jq.$each( ( el, i ) => {} ); // nl.forEach( ( el, i ) => {} );

// ........................

jq.$child(  0 ); // create a GSUjq object with the first child of each item.
jq.$child( -1 ); // create a GSUjq object with the last child of each item.
jq.$children();  // create a GSUjq object with all the children of each item.

// ........................

jq.$attr( "foo" );         // jq.$get( 0 ).getAttribute( "foo" );
jq.$attr( "foo", 21 );     // jq.$each( el => el.setAttribute( "foo", 21 ) );
// aliases
jq.$viewbox( w, h );       // jq.$attr( "viewBox", `0 0 ${w} ${h}` );
jq.$viewbox( x, y, w, h ); // jq.$attr( "viewBox", `${x} ${y} ${w} ${h}` );

// ........................

jq.$trigger( "click" ); // jq.$each( el => el.click() );
// aliases
jq.$click();            // jq.$trigger( "click" );
jq.$play();             // jq.$trigger( "play" );
jq.$pause();            // jq.$trigger( "pause" );

```