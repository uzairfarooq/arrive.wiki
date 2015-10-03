* Run test cases (`/tests/SpecRunner.html`) in all major browsers and make sure it runs fine in all [supported versions](https://github.com/uzairfarooq/arrive#browser-support) of browsers.
* Change version in `src/arrive.js` according to [semver](http://semver.org/) specifications as this is a [requirement](http://bower.io/docs/creating-packages/) of bower.
* Minify `/src/arrive.js` and add the minified content to `/minified/arrive.min.js`, don't forget to add copyright notice to the minified file.
* Update version in `bower.json`
* Update version in `package.json`
* Merge `dev` into `master` branch.
* Update version in `package.json`
* Publish new version on npm using: `npm publish`
* Test the new release.
* Create a new tag named `vx.x.x` and a new release named `arrive vx.x.x`.