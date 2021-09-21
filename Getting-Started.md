Welcome to the UnityRO wiki!

Getting started is as easy as [downloading Unity](https://store.unity.com/download). We're using version `2020.1.7f1`

After that, everything is just plug n play. You'll notice that we have a `config.json` file.

The file should look like something like this:
```
{
    "root": "C:/",
    "grf": ["rdata.grf", "data.grf"],
    "system": "System/"
}
```

> It's very important to note that because of a library limitation we must provide a custom grf in order to be able to run the client with all the current features (eg: Skill windows)

The same is valid for the standalone builds, but instead of being at `Assets` folder, the `config.json` will be located at `unityro_Data`