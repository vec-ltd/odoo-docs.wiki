## Rationale

I highly recommend using the reactive store pattern in order to share state across multiple components without having to pass props around.

## Create a store class

You will need a class that looks something like this:
const { reactive } = owl;

```js

class Store {

}

export const store = reactive(new Store());
```

Then in your components:

```js
import { store } from '../store.js'

class Component {

  store = useState(store)

}
```

You must use the useState helper so that the store becomes reactive.
