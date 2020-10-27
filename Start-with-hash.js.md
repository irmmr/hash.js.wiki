## How to use ?
To using `Hahs.js`, you need add `Hash.js` as a script to your html codes!
```html
<script src="path/to/hash.js"></script>
```

## Start
To start using `hash.js` you need to call the functions and use them. This calling in two methods: `window.location.HashModule.*` or `Hash.*`! This components are same and only called by different way.
```javascript
// use Hash.js main library
const hsh = new Hash.lib();
// or
const hsh = window.location.HashModule.lib;

// use Hash.js information
const inf = Hash.info();
// or
const inf = window.location.HashModule.info;

// use Hash.js event
Hash.event(listener, function () {
  // do somthing ...
});
// or
window.location.HashModule.event(listener, function () {
  // do somthing ...
});
```
