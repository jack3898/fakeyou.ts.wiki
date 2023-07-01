# Models

A model is a character or thing that you can use to generate things with. It's a pre-trained dataset that can recreate fake voices sometimes very convincingly!

## Direct access to models

You can access the model helper directly on the client, for example:

```ts
const model = await client.model.fetchModelByToken("TM:4e2xqpwqaggr");
```

Then, you can generate TTS:

```ts
const audio = await model?.infer(
    "Test! Put whatever you would like to synthesize here.",
);

await audio?.toDisk("./voice.wav");
```

There are also other methods you can use on the model that might be quite helpful! For example, you can fetch the creator of the model:

```ts
const model = await client.model.fetchModelByToken("TM:4e2xqpwqaggr");
const profile = await model?.fetchModelCreator();
```

And of course, it's fully typed.

![image](https://github.com/jack3898/fakeyou.ts/assets/28375223/38795cf4-5775-424c-bb8d-cb0035e7759a)

## Indirect access to models

Models are associated with things like creators and categories.

For example when searching for a user, you can fetch their models as an array and then generate some TTS audio:

```ts
const profile = await client.userProfile.fetchUserProfile("jackwright3898");
const models = await profile?.fetchUserModels();
const audio = await models?.[0].infer("Hey!");

await audio?.toDisk("./voice.wav");
```

And even categories:

```ts
const categories = await client.category.fetchRootCategories();
const models = await categories[0].fetchModels();
const audio = await models?.[0].infer("Hey!");

await audio?.toDisk("./voice.wav");
```

`fetchRootCategories` only returns categories that have no parent.

The possibilities are limitless!
