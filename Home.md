Next Js Eslint configuration.

```
npx install-peerdeps --dev eslint-config-nextjs
```


#### .eslintrc

```
{
  "extends": "nextjs",
  "rules": {
    "prettier/prettier": "error"
  },
  "plugins": ["prettier"]
}
```

#### .prettierrc

```
{
  "singleQuote": true,
  "semi": true,
  "printWidth": 100,
  "tabWidth": 2,
  "bracketSpacing": true,
  "jsxBracketSameLine": true,
  "arrowParens": "always"
}
```

Then follow same as reactjs husky configuration.
