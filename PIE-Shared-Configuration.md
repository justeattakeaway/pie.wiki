# Overview
We publish a number of shared configuration files as part of the **@justeattakeaway/pie-components-config** package. These configurations can be useful to your components follow as same conventions as the PIE component library and help to standardise configuration between the Core Component Library and it's consumers.

## Dependencies
If you wish to use our shared configuration, this can be extended by adding the required dependencies:

```bash
yarn add -D @justeattakeaway/pie-components-config
```

## tsconfig.json

Modifying your existing `tsconfig.json`:
```json
{
  "extends": "@justeattakeaway/pie-components-config/tsconfig.json"
  ...
```

### TypeScript Path Aliases
The shared configuration is loaded first, then overridden by packages inheriting the base tsconfig file. All relative paths found in the configuration file will be resolved relative to the configuration file from the **@justeattakeaway/pie-components-config** package. Because of this, we don't define any aliases in the shared configuration.

If you wish to utilise path aliases in your configuration, these should **not** be added to the **@justeattakeaway/pie-components-config**, and should instead be added to your existing **tsconfig.json** like so:


```json
{
  "extends": "@justeattakeaway/pie-components-config/tsconfig.json"
      "paths": {
        "@/*": ["./src/*"]
      },
  ...
```

## vite.config.js
We also provide a shared Vite configuration. You can extend this configuration by modifying your existing configuration:

```js
import viteConfig from '@justeattakeaway/pie-components-config/vite.config';

export default viteConfig;
```




