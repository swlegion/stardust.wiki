# Base Sizes

> ❗**WARNING**: Inches are approximated using the formula `MM / 25.4`. In TTS we should write:
>
> ```lua
> smallBaseSize = 27 / 25.4
> ```
>
> ... instead (or better yet, add a `toInches` helper function).

Base Size           | Example Unit        | MM         | Inches (TTS)    | Collider `.obj`
------------------- | ------------------- | ---------- | --------------- | ---------------
Small               | Rebel Trooper       | 27         | 1.06299         | [`colliders/small.obj`][s]
Medium              | 74-Z Speeder Bike   | 44         | 1.73228         | [`colliders/medium.obj`][m]
Large               | AT-RT               | 64         | 2.51969         | [`colliders/large.obj`][l]
Huge                | T-47 Airspeeder     | 94         | 3.70079         | [`colliders/huge.obj`][h]
Gigantic            | Saber-class Tank    | 144        | 5.66929         | [`colliders/gigantic.obj`][g]
Oblong              | TX225 GAVw Tank     | 169        | 6.65354         | 🚧 

[s]: https://github.com/swlegion/stardust/blob/master/assets/collider/small.obj
[m]: https://github.com/swlegion/stardust/blob/master/assets/collider/medium.obj
[l]: https://github.com/swlegion/stardust/blob/master/assets/collider/large.obj
[h]: https://github.com/swlegion/stardust/blob/master/assets/collider/huge.obj
[g]: https://github.com/swlegion/stardust/blob/master/assets/collider/gigantic.obj

# Movement Templates

> ❗**WARNING**: When using a notched base (any base but _Small_), there is a -6mm adjustment.
>
> In practice this means that a speed-2 move for a _Medium_ base, for example, is -0.23622in less.

Template Size       | MM        | Inches (TTS)    | Ruler `.obj` |
------------------- | --------- | --------------- | ------------ |
Speed 1             | 75        | 2.95276         | [`tools/movement/rulers/speed.1.obj`][S1]
Speed 2             | 125       | 4.92126         | [`tools/movement/rulers/speed.2.obj`][S2]
Speed 3             | 175       | 6.88976         | [`tools/movement/rulers/speed.3.obj`][S3]

[S1]: https://github.com/swlegion/stardust/blob/master/assets/tools/movement/rulers/speed.1.obj
[S2]: https://github.com/swlegion/stardust/blob/master/assets/tools/movement/rulers/speed.2.obj
[S3]: https://github.com/swlegion/stardust/blob/master/assets/tools/movement/rulers/speed.3.obj

# Movement Ruler Rings

> 🚧 _Currently only small (27mm) bases are supported_

## Small (27mm)

Template Size       | Ring  `.unity3d` |
------------------- | ---------------- |
Speed 1             | [`tools/movement/ranges/small.1.unity3d`][MS1]
Speed 2             | [`tools/movement/ranges/small.2.unity3d`][MS2]
Speed 3             | [`tools/movement/ranges/small.3.unity3d`][MS3]

[MS1]: https://github.com/swlegion/stardust/blob/master/assets/tools/movement/ranges/small.1.unity3d
[MS2]: https://github.com/swlegion/stardust/blob/master/assets/tools/movement/ranges/small.2.unity3d
[MS3]: https://github.com/swlegion/stardust/blob/master/assets/tools/movement/ranges/small.3.unity3d

# Range Ruler Rings

Unit Base Size      | Ring  `.unity3d` |
------------------- | ---------------- |
Small               | [`tools/ranges/small.unity3d`][RS]

[RS]: https://github.com/swlegion/stardust/blob/master/assets/tools/ranges/small.unity3d