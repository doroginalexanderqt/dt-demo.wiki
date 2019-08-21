### UI mocks options
So to implement frontend application while backend is not ready for use yet we can:
1. describe api calls in API Gateway and provide mockups there, but if we need to update something, either url/response or to provide new endpoint, we have to ask each time BE-guys to do it
1. another approach would be to make mocks on ui. Javasript and npm provides a lot of useful tools for it. 
For example: in frontend development we use Webpack to build a bundle and make some optimizations (split .js code, transpile ES6 into es5, minify it, etc) and Webpack provides [webpack-dev-server](https://webpack.js.org/configuration/dev-server/) and inside it encapsulates node.js express server, so we can make mocks here, it's very simple, you just define route and specify what should it return.
`app.route('/users', (req, res) => res.end([{id: 1, name: 'Joe'}])`
1. we can use [json-server](https://www.npmjs.com/package/json-server) package. It provides simple restfull api with a lot of helpers, such as sorting, filtering, paging, etc
1. use [Fiddler](https://www.telerik.com/fiddler) to intercept requests and set delay/provide needed response
1. to mock websocket connections there are a lot of libraries too, for example [mock-server](https://www.npmjs.com/package/mock-websocket), [ws-server](https://www.npmjs.com/package/ws-server)
