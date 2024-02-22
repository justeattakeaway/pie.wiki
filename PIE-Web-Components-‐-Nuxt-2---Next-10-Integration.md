# Migrating Web Components to Lit 3
As of the following npm versions, our components use Lit 3:

- pie-button 0.39.1 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-button@0.39.1) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-button)
- pie-switch 0.18.0 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-switch@0.18.0) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-switch)
- pie-card 0.14.2 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-card@0.14.2) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-card)
- pie-cookie-banner 0.11.4 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-cookie-banner@0.11.4) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-cookie-banner)
- pie-divider 0.9.2 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-divider@0.9.2) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-divider)
- pie-form-label 0.8.2 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-form-label@0.8.2) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-form-label)
- pie-icon-button to 0.21.3 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-icon-button@0.21.3) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-icon-button)
- pie-link 0.11.2 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-link@0.11.2) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-link)
- pie-modal 0.33.1 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-modal@0.33.1) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-modal)
- pie-notification 0.1.2 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-notification@0.1.2) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-notification)
- pie-spinner 0.2.2 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-spinner@0.2.2) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-spinner)
- pie-webc-core 0.12.0 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-webc-core@0.12.0) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-webc-core)
- pie-icons 4.9.3 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-icons@4.9.3) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-icons)
- pie-icons-react 4.12.0 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-icons-react@4.12.0) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-icons-react)
- pie-icons-vue 4.11.1 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-icons-vue@4.11.1) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-icons-vue)
- pie-wrapper-react 0.11.0 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-wrapper-react@0.11.0) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-wrapper-react)
- pie-icons-configs 4.5.1 | [Changelog](https://github.com/justeattakeaway/pie/releases/tag/@justeattakeaway/pie-icons-configs@4.5.1) | [npm](https://www.npmjs.com/package/@justeattakeaway/pie-icons-configs)


Most application shouldn't require any refactoring, however, in the event your application is using Webpack 4 (such as Nuxt 2 / Next 10), you will have to make a number of changes to your nuxt / next config, and add the following additional babel devDependencies:

```bash
yarn add --dev babel-loader@8 \
    @babel/plugin-transform-optional-chaining \
    @babel/plugin-transform-nullish-coalescing-operator \
    @babel/plugin-transform-logical-assignment-operators

```
[A Lit 3 with Webpack 4 migration guide can be found here](https://lit.dev/docs/releases/upgrade/#using-lit-3-with-webpack-4).



Be sure to take a look at our [Next 10](https://github.com/justeattakeaway/pie/blob/main/apps/examples/wc-next10/next.config.js#L14-L34) / [Nuxt 2](https://github.com/justeattakeaway/pie/blob/main/apps/examples/wc-nuxt2/nuxt.config.js#L45-L61) configs if you need any further guidance!

## React / NextJS Consumers
For React consumers, including NextJS, you will have to list [@lit/react](https://www.npmjs.com/package/@lit-labs/react) as a dependency in your project as seen [here](https://github.com/justeattakeaway/pie/blob/main/apps/examples/wc-react18/package.json#L8). this step might change in the near future to be part of our core package.  


## Vue 2
For Vue 2 consumers, you'll need to ensure the newly installed plugins are registered within your `vue.config.js` like so:

```js
module.exports = {
  configureWebpack: {
    module: {
      rules: [
        {
          test: /\.(mjs|js|jsx)$/,
          use: {
            loader: 'babel-loader',
            options: {
              plugins: [
                '@babel/plugin-transform-logical-assignment-operators',
                '@babel/plugin-transform-nullish-coalescing-operator',
                '@babel/plugin-transform-optional-chaining',
              ]
            }
          }
        }
      ]
    }
  }
}
```


