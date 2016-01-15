# Best Practices

## NPM practices
### npm install -g -> This will install packages in {prefix}/lib/node_modules, where {prefix} is usually something like /usr/local.

### npm install --save <packageName>
Downloads the package and records it as a production dependency in your package.json

### npm install --save-dev
Downloads the package and records it as a development dependency in your package.json.  This means that it will not
be included when publishing the module.

## Development Practices
### nodemon
npm install -g nodemon

Now, run your apps using "nodemon app.js" instead of node "app.js".  Nodemon will restart your node app when changes to the filesystem are detected.

### npm install -g node-inspector
When you run node-debug "app.js", this will start with a debug window open.