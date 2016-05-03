This is the roadmap for **retax** only. You could see the roadmap of **retax-components** [here](https://github.com/retaxJS/retax-components/wiki/Roadmap).

# Post 1.0
* [x] Do: Give the possibility to the user to use his own template file. At the moment, retax use [this](https://github.com/retaxJS/retax-core/blob/master/src/components/Html/Html.tsx) component to bootstrap the app
  * The main issue with this is that it heavily relies on **webpack-isomorphic-tools** and **react-helmet**.
* [ ] Do: Reduce bundle size. We should require dynamically each module in [retax-client](https://github.com/retaxJS/retax-client) and [retax-server](https://github.com/retaxJS/retax-server)
* [x] Consider: Remove the dependency [webpack-isomorphic-tools](https://github.com/halt-hammerzeit/webpack-isomorphic-tools). This is prone to errors and it is very specific to webpack.
* [ ] Consider: Create an UMD build

# 1.0
* [x] Add more tests for [retax-core](https://github.com/retaxJS/retax-core)
* [ ] Increase **retax-core** coverage to 100%
* [x] Add more examples (at least one more showing how to create an API and how to inject it into an actions creator)