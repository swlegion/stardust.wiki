Stardust uses a wide variety of [Tabletop Simulator compatible asset files][1] (`.obj`, `.unity3d`, image files).

[1]: https://kb.tabletopsimulator.com/custom-content/asset-importing/

# Development

Some assets are relatively simple to produce/source, and we do not host the "raw" forms (e.g. Photoshop, Unity Project) for them. For more complicated or common assets, we have a [private repository](https://github.com/swlegion/assets). Please [ask one of the development leads](https://github.com/swlegion/stardust/wiki/Contact) for access, and explain why.

It is highly recommended to run with `Mod Caching` disabled when developing:

![](https://user-images.githubusercontent.com/168174/82128298-f6246b00-976e-11ea-9755-71a6ab9d2015.png)

_Disable (un-check) `Mod Caching`_

# Hosting

All _finished_ asset files (asset files that are directly imported into the mod) are hosted in the main source tree, under [`/assets`](https://github.com/swlegion/stardust/tree/master/assets). At development time (e.g. as a result of `npm start`), all URLs are re-written to point to [`localhost`](https://en.wikipedia.org/wiki/Localhost) (e.g. your device). So for example, a reference that is written like this:

```lua
object.setCustomObject({
  mesh = 'https://assets.swlegion.dev/templates/move/speed-1.obj'
})
```

... would be silently re-written as:

```lua
object.setCustomObject({
  mesh = 'https://localhost:12345/templates/move/speed-1.obj'
})
```

# Testing with others

The asset workflow right now does not support non-Single-player games, as other users that connect would not be able to resolve the Asset URLs. You can build a version of the mod that uses _GitHub_ as the asset source location to be able to test with others:

```bash
$ npm run build -- --use-github-for-assets
```

> ❗ GitHub is not meant to be used for hosting files, so please only do this for testing! 

# Publishing

🚧 _**Under construction**: We don't currently have a finished publishing workflow._

A release workflow (_not currently completed_) would have specific asset URLs point to a location on the [Steam Cloud][3].

For an example of how this might work in the near future, see the [`_redirects`](https://github.com/swlegion/go.swlegion.dev/blob/master/_redirects) file on `go.swlegion.dev`, or below:

```
/templates/move/speed-1.obj                 http://cloud-3.steamusercontent.com/ugc/somelongalphanumericurl/
```

# Resources

Useful resources when working with assets.

## Tabletop Simulator Knowledge Base

* [Asset Creation][1]
* [Asset Importing][2]
* [Cloud Manager][3]
* [Custom Assetbundle][4]
* [Custom Model][5]
* [Custom Token][6]
* [Custom Deck][7]

[1]: https://kb.tabletopsimulator.com/custom-content/asset-creation/
[2]: https://kb.tabletopsimulator.com/custom-content/asset-importing/
[3]: https://kb.tabletopsimulator.com/custom-content/cloud-manager/
[4]: https://kb.tabletopsimulator.com/custom-content/custom-assetbundle/
[5]: https://kb.tabletopsimulator.com/custom-content/custom-model/
[6]: https://kb.tabletopsimulator.com/custom-content/custom-token/
[7]: https://kb.tabletopsimulator.com/custom-content/custom-deck/