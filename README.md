# Castle of Illusion

<p align="center"><img src="oz.png" width="480"></p>

This is a native port of Castle of Illusion Starring Mickey Mouse (2013) for the PSVita.

It is a C++ reimplementation of the engine of the Android version (`libViewer_GP.so`), rebuilt from the original ARM code. It does not use a loader or any Android emulation: the game runs directly on the Vita, using the original game data.

## Features

- Native 960x544 resolution.
- Runs at 30 FPS.
- 4x MSAA on the 3D scene.
- Rendering on a second CPU core, while the game logic runs on the first.
- Level files are read ahead on another thread to shorten loading times.
- Button prompts show the Vita buttons instead of touch instructions, in all six languages.
- Full controller navigation, menus and stage clear screen included.

## How to Install

- Create the folder `ux0:data/oz`.
- Copy the obb data of the 1.4.5 version into it, renamed `data.pak`.
  - SHA-256 of `data.pak`: `0a4daa715d41bc6f8334ee1816d3b3c7ae44c8ef4d97a8a8ef0bde29b644b5af`
- Copy the shaders in `OZ0000001.zip` to `ux0:data/shader_cache` (you should end up with `ux0:data/shader_cache/OZ0000001/`).
- Install `oz.vpk`.

## Changelog

### v.1.0

- Initial release.

## Credits

- Rinnegatamante for [vitaGL](https://github.com/Rinnegatamante/vitaGL).
- [Bullet Physics](https://github.com/bulletphysics/bullet3)
