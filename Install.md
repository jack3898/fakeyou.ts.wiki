# Setup and configuration

Ready to start with fakeyou.ts?

`cd` to a directory you wish to store the project:

```bash
cd your/dir
```

Then initialise a new npm package:

```bash
npm init -y
```

You first need to install the package from npm:

```bash
npm install fakeyou.ts@latest
```

`package.json` must include:

```json
{
    "type": "module"
}
```

This makes your package use ESModules. ESModules are a standard built-in to JS and as such I have decided that is the best way to bundle this package up. One nice small thing you get is top-level await, so you can use async operations at the very start of your app.

Use of CommonJS is not supported and attempting to use this package in a CommonJS project will result in errors! There are ways to get around it, but they are hacky (like dynamic imports).

If you use TypeScript the `tsconfig.json` must include:

```json
{
    "compilerOptions": {
        "module": "ESNext"
    }
}
```

This tells TypeScript to transpile your code to ESModules.

Then in your project, import the package and optionally, login!

```ts
import Client from "fakeyou.ts";

const client = new Client({
    logging: false, // false is default but you can set to true for log info
});

// This step is optional! But you will lose any TTS history and premium benefits. Some methods may return null as they can only return results when logged in.
await client.login({
    username: "username",
    password: "password",
});
```

## Start using the client!

Once you have initialised your client it's all good to go!

There are some out-of-the-box properties on the client object that you can use to kick-start your application.

![image](https://github.com/jack3898/fakeyou.ts/assets/28375223/59545507-3c50-41ae-b2d2-1a9f85e5ecfa)

Just navigate into them and see what you can use!