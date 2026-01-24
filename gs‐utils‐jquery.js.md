This file contains a little re-implementation of the famous [jQuery](https://github.com/jquery) library. The goal is to have the same *function chaining* and an elegant way to manipulate a single DOM element or an entire list at the same time.  
For example:

``` js
// Native JS
element.querySelectorAll( ".clazz" ).forEach( el => {
    el.setAttribute( "foo", 21 );
    el.addEventListener( "click", () => {} );
} );

// jQuery mindset
$( element, ".clazz" )
    .$attr( "foo", 21 )
    .$on( "click", () => {} );
```


``` js
/**    jQuery style                                     Native way                                             **/
/**...............................................**...........................................................**/
/**/   const a = jq.$getAttr( "a" );             /**/   const a = el.getAttribute( "a" );                     /**/
/**...............................................**...........................................................**/
/**/   const [ a, b ] = jq.$getAttr( "a", "b" ); /**/   const a = el.getAttribute( "a" );                     /**/
/**/                                             /**/   const b = el.getAttribute( "b" );                     /**/
/**...............................................**...........................................................**/
/**/   const h = jq.$hasAttr( "a" );             /**/   const h = el.hasAttribute( "a" );                     /**/
/**...............................................**...........................................................**/
/**/   jq.$rmAttr( "a" );                        /**/   el.removeAttribute( "a" );                            /**/
/**...............................................**...........................................................**/
/**/   jq.$rmAttr( "a", "b" );                   /**/   el.removeAttribute( "a" );                            /**/
/**/                                             /**/   el.removeAttribute( "b" );                            /**/
/**...............................................**...........................................................**/
/**/   jq.$addAttr( "a" );                       /**/   el.setAttribute( "a", "" );                           /**/
/**...............................................**...........................................................**/
/**/   jq.$addAttr( "a", "b" );                  /**/   el.setAttribute( "a", "" );                           /**/
/**/                                             /**/   el.setAttribute( "b", "" );                           /**/
/**...............................................**...........................................................**/
/**/   jq.$setAttr( "a", "hello" );              /**/   el.setAttribute( "a", "hello" );                      /**/
/**...............................................**...........................................................**/
/**/   jq.$setAttr( {                            /**/   el.setAttribute( "a", "hello" );                      /**/
/**/       a: "hello",                           /**/   el.setAttribute( "b", "world" );                      /**/
/**/       b: "world",                           /**/                                                         /**/
/**/   } );                                      /**/                                                         /**/
/**...............................................**...........................................................**/
/**/   jq.$viewbox( w, h );                      /**/   el.setAttribute( "viewBox", `0 0 ${w} ${h}` );        /**/
/**/   jq.$viewbox( x, y, w, h );                /**/   el.setAttribute( "viewBox", `${x} ${y} ${w} ${h}` );  /**/
```