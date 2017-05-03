Doesn't work, as reflex-dom replaces the entire DOM; thus, it doesn't read the existing DOM and merge it's own changes on top of it. This makes it unusable for a universal application setup, i.e. prerendering the HTML statically on the server and "inflating" it when the javascript finishes loading and initializing.

Code used to this:

```javascript
<!DOCTYPE html>
<html>
  <head>
    <script language="javascript" src="rts.js"></script>
    <script language="javascript" src="lib.js"></script>
    <script language="javascript" src="out.js"></script>
  </head>
  <body>
      <h1>Loading...</h1>
      <script type="text/javascript" charset="utf-8">

          // register event listeners. if they're still there
          // after the js finishes loading, the DOM-nodes are 
          // still the same and reflex' changes have been merged 
          // into them.
          var el = document.querySelector('h1');
          el.addEventListener('click', e => console.log('click', e));
          el.addEventListener('change', e => console.log('change', e));
          
          h$main(h$mainZCZCMainzimain); // the code from runmain.js
      </script>
  </body>
  <!--
  <script language="javascript" src="runmain.js" defer></script>
  -->
</html>
```