**UMD**

`--umd moduleName`

**CommonJS**

`--cjs`

In these two ways you always don't want to generate an `html` file along them, use `--disable-html` to do that.

-

We are using [`babel-plugin-add-module-exports`](https://github.com/59naga/babel-plugin-add-module-exports), so instead of writing this:

```js
const foo = require('you-library').default
```

You simply write:

```js
const foo = require('you-library')
```