[SugarSS](https://github.com/postcss/sugarss) is a parser for PostCSS to let you write CSS in indent-based style. Just like Sass/Stylus syntax.

You can use it in two ways:

- via `--sugarss` flag
- Set `tooling.sugarss` to be `true` in `package.json`

```json
{
  "tooling": {
    "sugarss": true
  }
}
```