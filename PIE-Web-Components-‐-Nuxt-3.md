First, install `lit` and `nuxt-ssr-lit` into your application. These are used to get the web componets working.

Then, install our CSS library `pie-css` and any. components you wish to use (or icons). Such as `pie-button` and `pie-icons-webc`.

To get our components working, ensure you are applying the following rules to your `nuxt.config.ts` file:

```ts
export default defineNuxtConfig({
  ssr: true,
  modules: [
      ['nuxt-ssr-lit', { litElementPrefix: ['pie-', 'icon-'] }]
  ],
  imports: {
      transform: {
          // Stop Nuxt trying to compile component packages in the monorepo
          exclude: [/\bpie-\b/, /\bicon-\b/],
      },
  },
  css: ['@justeattakeaway/pie-css'],
});
```

This ensures that Nuxt/Vue recognise the pie components and our icons as custom elements and not Vue components. Our component selectors start with `pie-` and our icons start with `icon-`. It also adds our base CSS to the project, which styles the web components.

In your components, you should be able to render components like so:

```js
<script setup>
import { PieButton } from '@justeattakeaway/pie-button'
import { IconClose } from '@justeattakeaway/pie-icons-webc'
</script>

<template>
  <div>
    <pie-button>
      <icon-close></icon-close>
      hello, world
    </pie-button>
  </div>
</template>
```