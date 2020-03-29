## Testing

The AriaComponents code is not pre-compiled, so there are additional setup steps beyond installing [babel-jest](https://www.npmjs.com/package/babel-jest).

First, ensure the project uses `babel.config.json` as the [Babel configuration file](https://babeljs.io/docs/en/configuration#babelconfigjs) (`babel.config.js` also works!). Then, whitelist `aria-components` in the manner outlined in this [`transformIgnorePatterns` example](https://jestjs.io/docs/en/tutorial-react-native#transformignorepatterns-customization).

```javascript
jest: {
  transformIgnorePatterns: [
    'node_modules/(?!(aria-components)/)',
  ],
}
```