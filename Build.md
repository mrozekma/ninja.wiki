# Production build

To build Ninja in production mode, install dependencies and then run the `build` target:

```
yarn install
yarn build
```

This will output build artifacts, including the main `index.html`, to the `dist` folder.

## Self-contained build

To build Ninja in a single self-contained HTML file, set the `SELF_CONTAINED` environment variable.

```
yarn install
SELF_CONTAINED=true yarn build
```

This will output the same build artifacts to the `dist-sc` folder, but notice the generated `index.html` is much larger. This file has all the other artifacts bundled within it, and can be copied and used anywhere without the other files.

If you're just looking to download this self-contained file rather than build it yourself, it's available [here](https://ninja.mrozekma.com/ninja.html).

# Development build

When developing Ninja, you can use the `serve` target to start a development server. This supports useful development features like hot reloading.

```
yarn install
yarn serve
```
