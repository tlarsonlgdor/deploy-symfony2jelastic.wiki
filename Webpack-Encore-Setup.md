## Webpack Encore
### Install dotenv-flow-webpack
In order to do a Webpack Encore production build during the deploy-symfony2jelastic deploy, you'll need to install dotenv-flow-webpack into the node part of your project. This is to provide Dotenv functionality to that part of the project. To install, follow the instructions [here](https://www.npmjs.com/package/dotenv-flow-webpack).

### Add .env.production
You can generally use the same .env and .env.local files that are already used for the main part of your Symfony project. However, you'll need to add a .env.production file that will include any production variable values you need to have in the Webpack Encore front end. 

### Modify webpack.config.js
You need to add 
```
process.env.NODE_ENV === Encore.isProduction()?'production':'development';
```
after 
```
if (!Encore.isRuntimeEnvironmentConfigured()) {
    Encore.configureRuntimeEnvironment(process.env.NODE_ENV || 'dev');
}
```
in webpack.config.js. You also need to add 
```
.addPlugin(new DotenvFlow())
```
in the Encore configuration section. You may also have to add
```
let webPackConfig = Encore.getWebpackConfig();
webPackConfig.plugins.push(new DotenvFlow());

module.exports = webPackConfig;
```
in place of the `module.exports = Encore.getWebpackConfig();`
However, this might not be necessary.

Now Webpack Encore will build production properly when you run `yarn encore production`. Otherwise, it will default to development.
