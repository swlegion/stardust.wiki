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
Small               | Rebel Trooper       | 27         | 1.06299         | 🚧 
Medium              | 74-Z Speeder Bike   | 44         | 1.73228         | 🚧 
Large               | AT-RT               | 64         | 2.51969         | 🚧 
Huge                | T-47 Airspeeder     | 94         | 3.70079         | 🚧 
Gigantic            | Saber-class Tank    | 144        | 5.66929         | 🚧 
Oblong              | TX225 GAVw Tank     | 169        | 6.65354         | 🚧 

# Movement Templates

> ❗**WARNING**: When using a notched base (currently any base but _Small_), there is a -6mm adjustment.
>
> In practice this means that a speed-2 move for a _Medium_ base, for example, is -0.23622in less.

Template Size       | MM        | Inches (TTS)    | Ruler `.obj` | Projection `.unity3d`
------------------- | --------- | --------------- | ------------ | ---------------------
Speed 1             | 75        | 2.95276         | 🚧           | 🚧
Speed 2             | 125       | 4.92126         | 🚧           | 🚧
Speed 3             | 175       | 6.88976         | 🚧           | 🚧
