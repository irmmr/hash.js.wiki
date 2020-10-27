> All documents are written with the first method, but you can use your own method.
# Information
To get information like `version` from library.
```javascript
const inf = new Hash.info();
console.log(inf.hashVersion); // 1.4
console.log(inf.packVersion); // 1.5
```

# Library
To manage the page's hash.

## Set
**VALUE ? QUERY**

### `.set(val string) : boolean`  Set a string
```javascript
// calling hash library
const hs = new Hash.lib();

// set a string to page's hash
hs.set('hello?a=b&c=12'); // page's hash -> #hello?a=b&c=12
```

### `.setValue(value string) : boolean`  Set the value
```javascript
// calling hash library
const hs = new Hash.lib();

// set a value to page's hash
hs.setValue('hello'); // page's hash -> #hello
```

### `.setQuery(queries object) : boolean` Set the query
```javascript
// calling hash library
const hs = new Hash.lib();

// set a query to page's hash
hs.setQuery({
    a : 'b',
    c : 'd',
    e : null,
    r : 12
}); // page's hash -> #?a=b&c=d&e&r=12
```

> The `set()` function changes all value of page's hash but `setValue()` and `setQuery()` only changes the value and query.
```javascript
// calling hash library
const hs = new Hash.lib();

// set hash value
hs.setValue('abc'); // Page's hash -> #abc
hs.setQuery({ a : 'b', t : 1 }); // Page's hash -> #abc?a=b&t=1
```

## Get
> You imagine the page's hash is `#hello?a=b&c=p&t=o`.
### `.get() : string`  Get the all page's hash
```javascript
// calling hash library
const hs = new Hash.lib();

// get page's hash. 
console.log(hs.get()); // hello?a=b&c=p&t=o
```

### `.getValue() : string`  Get value of page's hash
```javascript
// calling hash library
const hs = new Hash.lib();

// get the page's hash value
console.log(hs.getValue()); // hello
```

### `.getQuery(queriesName string|array = '') : object` Get query of page's hash
```javascript
// calling hash library
const hs = new Hash.lib();

// get all of queries
console.log(hs.getQuery()); // Object {a:"b",c:"p",t:"o"}

// get one query
console.log(hs.getQuery('c')); // Object {c:"p"}

// get some queries
console.log(hs.getQuery(['a', 'c'])); // Object {a:"b",c:"p"}
```

## Remove
> You imagine the page's hash is `#hello?a=b&c=p&t=o`.

### `.remove(str string|array) : boolean` Remove some parts/words/chars
```javascript
// calling hash library
const hs = new Hash.lib();

// remove action
hs.remove('o'); // Page's hash -> #hell?a=b&c=p&t=

// remove more words
hs.remove(['l', '?', '&', '=']); // Page's hash -> #heoabcpto
```

### `.removeValue(str string|array) : boolean` Remove some values
```javascript
// calling hash library
const hs = new Hash.lib();

// remove action
hs.removeValue('o'); // Page's hash -> #hell

// remove more words
hs.removeValue(['l', 'o']); // Page's hash -> #he
```

### `.removeQuery(queriesName string|array) : boolean` Remove some queries
```javascript
// calling hash library
const hs = new Hash.lib();

// remove action
hs.removeQuery('a'); // Page's hash -> #hello?c=p&t=o

// remove more words
hs.removeQuery(['a', 't']); // Page's hash -> #hello?c=p
```


## Have (Check for existence)
> You imagine the page's hash is `#hello?a=b&c=d&t=o`.

### `.have(str string) : boolean` Check for hash existence
```javascript
// calling hash library
const hs = new Hash.lib();

// have action
console.log(hs.have()); // true
console.log(hs.have('llo')); // true
console.log(hs.have('?')); // true
console.log(hs.have('?!')); // false
```

### `.haveValue(str string) : boolean` Check for hash value existence
```javascript
// calling hash library
const hs = new Hash.lib();

// have action
console.log(hs.haveValue()); // true
console.log(hs.haveValue('llo')); // true
console.log(hs.haveValue('s')); // false
console.log(hs.haveValue('o')); // true
```

### `.haveQuery(queriesName string|array) : boolean` Check for hash query existence
```javascript
// calling hash library
const hs = new Hash.lib();

// have action
console.log(hs.haveQuery()); // true
console.log(hs.haveQuery('a')); // true
console.log(hs.haveQuery('h')); // false
console.log(hs.haveQuery(['a', 'c'])); // true
```

## Clear (Clear all parts of hash)
> You imagine the page's hash is `#hello?a=b&c=d`.

### `.clear(clearSharp boolean = true) : boolean` Clear all page's hash
```javascript
// calling hash library
const hs = new Hash.lib();

// clear action
hs.clear(); // Page's hash -> (nothing)
hs.clear(false); // Page's hash -> #
```

### `.clearValue() : boolean` Clear page's hash value
```javascript
// calling hash library
const hs = new Hash.lib();

// clear action
hs.clearValue(); // Page's hash -> #?a=b&c=d
```

### `.clearQuery() : boolean` Clear page's hash query
```javascript
// calling hash library
const hs = new Hash.lib();

// clear action
hs.clearQuery(); // Page's hash -> #hello
```

## Add
> You imagine the page's hash is `#hello?a=b&c=d&q`.

### `.add(str string) : boolean` Add a string to page's hash
```javascript
// calling hash library
const hs = new Hash.lib();

// add action
hs.add('simple'); // Page's hash -> #hello?a=b&c=d&qsimple
```
