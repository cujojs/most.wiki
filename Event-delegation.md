Use [`@most/dom-event`](https://github.com/mostjs/dom-event) to create a stream from a `click` event. 

By adding `filter` in conjunction with [Element.matches](https://developer.mozilla.org/en-US/docs/Web/API/Element/matches) we can specify which element we want to observe and in this case get the `textContent` from the element.

```es6
import { click } from '@most/dom-event'

const container = document.querySelector('.container')

click(container)
    .filter(e => e.target.matches('.hello'))
    .observe(e => console.log(e.target.textContent))
```