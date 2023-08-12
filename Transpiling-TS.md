# How to transpile from TS to JS

Transpiling from TypeScript to JavaScript is a crucial step in the development process to ensure proper compatibility, performance, and maintenance of your code across different environments and platforms.
TypeScript is a superset of JavaScript that adds static typing and other features to JS. However, browsers and native JS execution environments don't understand TypeScript directly, so transpiling it to plain JS is necessary before deployment.

## Babel

Babel is a widely used tool in web development for transpiling modern ECMAScript (ES) code into older versions, making the code compatible with browsers and environments that might not support the latest ES features. It allows developers to write code using newer language features like arrow functions, classes, async/await, and more, and then converts this code into an older version of ES that can run in older browsers and environments.

### Step by step configuration

1. Install all these devs dependencies in your project:

```
yarn add @babel/cli @babel/core @babel/node @babel/plugin-proposal-class-properties @babel/plugin-proposal-decorators @babel/preset-env babel-plugin-module-resolver babel-plugin-transform-typescript-metadata @babel/preset-typescript -D 
```

2. Create a `babel.config.js` file with this configuration:

```
module.exports = {
    presets: [
        ["@babel/preset-env", { targets: {node: "current"}}],
        "@babel/preset-typescript",
    ],
    plugins: [
        "module-resolver",
        "babel-plugin-transform-typescript-metadata",
        ["@babel/plugin-proposal-decorators", { legacy: true}],
        ["@babel/plugin-proposal-class-properties", { loose: true}],
    ]
}
```

3. In `package.json` file, add this following script:

```
 "build": "babel src --extensions \".js,.ts\" --out-dir dist --copy-files"
```

4. Run `yarn build`. If everything goes well, you will see a success message, and a folder named `dist` will be created.

5. Don't forget to add the `dist` folder's name within the `.gitignore` file