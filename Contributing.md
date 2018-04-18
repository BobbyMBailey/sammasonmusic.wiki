_While the [Sam Mason Music Website](https://www.sammasonmusic.com) connects the reader/listener with Sam Mason, the following article connects a Product Developer with contributing to the source code and product features of Sam Mason Music website_


# Getting Started
The focus of this article is for Sam Mason another developer to follow our instructions and improve them over time. It's not a general guidance and if you're a seasoned developer you can follow along and do as you see fit.

## Dependencies
1. Install Node through Node Version Manager
2. Install SourceTree 
3. Install Yarn
4. Install project dependencies through `yarn install`

# Making Changes
Our build tools, testing tools, and general development tools uses NPM Scripts (`yarn` is preferred). We [focus on using NPM scripts only](https://www.keithcirkel.co.uk/how-to-use-npm-as-a-build-tool/) and [examples on such an approach can bee seen here](https://github.com/keithamus/npm-scripts-example)

## Linting
When you modify CSS, HTML, or Javascript on the site make sure to run `yarn lint` to verify the code complies to the standards set forth. Doing so allows us to focus on Design and Ideas in the Pull Request phase and avoid debates over code style.

CSS Linting is https://github.com/stylelint/stylelint-config-standard

## Testing
While `yarn test` runs linting and unit tests, you can run just unit tests by `yarn test:unit`. The Integration Tests (aka e2e) are executed via `yarn e2e` _(more details coming soon...)_

# PreLaunch Articles and Solutions for the GSS Team
## Testing
* https://github.com/vuejs/vue-test-utils-mocha-webpack-example
* [VueMaterial's approach](https://github.com/vuematerial/vue-material/blob/dev/src/components/MdTooltip/MdTooltip.test.js) Personally I prefer putting the tests with the elements we want to test.
* [Vue Component LifeCycle Testing](https://eddyerburgh.gitbooks.io/avoriaz/content/)

## Build
Fixing [Loader Configurations](https://github.com/nuxt/nuxt.js/issues/387#issuecomment-327229427). The solution currently in place is taken from [here](https://github.com/nuxt/nuxt.js/issues/772). This allows us access to using node_modules in our SCSS blocks

## SCSS organization of Colors and Typography 
Coding Style idea https://github.com/thisguyscode/nuxt-styleguide/blob/master/assets/styles/values/values.typography.scss