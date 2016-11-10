Sometimes when dealing with promises you only want the results of those resolved and don't care about rejections.

A case maybe that you have an array of urls and some of those urls may timeout or might not exist altogether:

```js
import {fromPromise, from, empty} from 'most'

const ignoreErrors = promise => fromPromise(promise).recoverWith(empty)

from([
  Promise.resolve('hello'),
  Promise.reject('boom'),
  Promise.resolve('world!'),
  Promise.reject('bang!!')
])
.chain(ignoreErrors)
.observe(console.log) 
// logs
// => hello 
// => world
```

For the sake of brevity we can pretend those array of promises are urls and the ones that `reject` are the ones we need to ignore.

The main function here is `ignoreErrors` which simply takes a promise argument says if any time a promise fails or `rejects`

take those errors and `recoverWith` or rather replace those errors with an `empty` stream (a stream that has ended already and contains no events).
