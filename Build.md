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

## URL shortening

Ninja's share URLs are quite long, but supporting URL shortening is tricky in an app with no server. There's some hacky support for integrating URL shortening into Apache, assuming that's the web server you're using to host Ninja (it's possible this same setup can be used with other web servers, but I haven't looked into it).

The actual short URL generation and mapping is provided by a [Python script](https://github.com/mrozekma/ninja/blob/master/scripts/short.py). Store this script on your web server, and add the following to your Apache configuration:

```apache
RewriteEngine on
RewriteMap short "prg:/path/to/short.py /path/to/short.db"
RewriteRule "^/s/new/(.+)$" "/s/${short:new $1}?no-redirect" [R,L]
RewriteCond "%{QUERY_STRING}" "no-redirect"
RewriteRule "^/s/[0-9a-zA-Z]{8}$" "-" [R=201]
RewriteRule "^/s/[0-9a-zA-Z]{8}$" "/ninja.html?#${short:get %{REQUEST_URI}}" [R,L,NE]
```

A number of paths in the above snippet may need to be adjusted:

* `/path/to/short.py` is where you stored `short.py` on your web server.
* `/path/to/short.db` is the path where the script should store mappings so they can persist across Apache restarts. This is optional; if omitted the mappings are saved in memory but will be lost when Apache restarts.
* `/s/` is the short link scheme; short links will be of the form http://example.com/s/12345678. If you're changing this, make sure you change every occurrence.
* `/s/new` is the route Ninja will use to contact the script and register a new short link.
* `/ninja.html` is the virtual path to Ninja on the web server. This would mean that you're serving Ninja at http://example.com/ninja.html.

Then build Ninja with the `SHORTENER` environment variable set to the route Ninja should use to create a new link (the full script will be appended to this URL):

```
yarn install
SHORTENER=http://example.com/s/new/ yarn build
```

# Development build

When developing Ninja, you can use the `serve` target to start a development server. This supports useful development features like hot reloading.

```
yarn install
yarn serve
```
