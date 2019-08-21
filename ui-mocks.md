### UI mocks options
So to implement frontend application while backend is not ready for use yet we can:
1. describe api calls in API Gateway and provide mockups there, but if we need to update something, either url/response or to provide new endpoint, we have to ask each time BE-guys to do it
1. another approach would be mocks on ui. Javasript and npm provides a lot of useful tools for it. 
For example: in frontend development we use Webpack to build a bundle and make some optimizations (split js code, minify it, etc) and Webpack provides 