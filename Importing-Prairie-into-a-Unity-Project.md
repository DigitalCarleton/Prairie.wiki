Like all Unity packages, Prairie is simply a collection of asset files, including scripts, prefabs, and more. Once these assets are loaded inside your project, all of Prairie's tools and extensions become accessible.

### Dependencies
Prairie relies on a few other pieces of code we are not allowed to package alongside our software. Unity's built in `Unity/Standard Assets/Characters` (and its dependencies) must be imported before Prairie will function correctly.

[Instructions on how to import standard Unity assets can be found here](https://docs.unity3d.com/Manual/HOWTO-InstallStandardAssets.html).

# In-Dev Build Installation
If you'd like the most up to date working copy of Prairie (which may contain bugs) for testing, you can clone/download our [repository on Github](https://github.com/mjavaly/Prairie).

Our repo contains some superfluous content for internal testing and development. The two directories that must be dragged into your project's `Assets/` folder are:
- `Project/Assets/plugins/`
- `Project/Assets/Prairie/Framework/`
- `Project/Assets/Editor`

> **Note:** The `Editor` folder is special. While the other folders can be placed _anywhere_ inside your project's `Assets/` folder (and be renamed and reorganized), the `Editor` folder _must_ be placed at the root of your `Assets/` directory, and must be called "Editor".

# Beta Build Installation
Currently, there is no stable build intended for public release.