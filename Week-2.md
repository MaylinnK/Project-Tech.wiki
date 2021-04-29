# Chapter 15: 'Handling Events'

Handlers allow us to notify our code when an event occurs.   
```
<p>Click this document to activate the handler.</p>  
<script>  
  window.addEventListener("click", () => {  
    console.log("You knocked?");  
  });  
</script>
```
`window` represents the window that contains the document. `addEventListener` lets you add an event that will trigger the function.

Using `onclick` will have the same effect as using `addEventListener`, except `addEventListener` lets you add multiple handlers.  
`removeEventListener` removes a handler, it must have the same function value as `addEventListener`.

`stopPropagation` prevents handlers higher in the script from triggering a function.  
`preventDefault` prevents default behaviour of an element. (Ex. links wont be followed).

`keydown` is when you press a button  
`keyup` is when you release a button

Pointer events can be done by mice, touchpads, trackballs and touchscreens. These all produce different kinds of events.

`setTimeout` lets you set a timer for the activation of a function.  
To cancel the function with the timeout, you can use `clearTimeout`  
`setInterval` and `clearInterval` work similarly, except are used to repeat timers every x miliseconds