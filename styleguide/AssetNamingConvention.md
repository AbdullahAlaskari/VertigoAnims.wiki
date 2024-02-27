
Assets require the correct naming structure in order to automate mundane tasks such as import settings, Prefab setup and so on.

Each asset type has it’s own prefix. Materials have “m_“, textures have “t_” and so on.

## Base Asset Name

[**AssetTypePrefix**]\_[**AssetName**]\_[**Descriptor**]\_[**OptionalVarientLetterOrNumber**]

In general, assets will follow this structure. In-depth naming structure and style will be explained in each asset type section.

- **[AssetTypePrefix]** Identifies the type of Asset, refer to the table below for details.
- **[AssetName]** The name of the Asset, more in depth in the Asset Category section.
- **[Descriptor]** provides additional context for the Asset, to help identify how it is used. For example, whether a texture is a normal map or an albedo map.
- **[OptionalVarientLetterOrNumber]** is optionally used to differentiate between multiple versions or variations of an asset.

## Asset Types

### Common

|Asset                  |Prefix |Suffix |Notes  |
|:---                   |:---:  |:---:  |:---   |
|Static Mesh            |sm_    |--     |Any mesh that is not skinned (Map meshes, UI 3d meshes, etc..) |
|Skinned Mesh           |sk_    |--     |Skinned Meshes (Weapons, characters)   |
|Texture                |t_     |--     |All textures. This does not include sprites ie. UI, ui uses “ui_” instead  |
|Material               |m_     |--     |All materials  |
|Prefab                 |p_     |--     |All prefabs    |
|ParticleSystem/Effects |fx_    |--     |Particle Systems and/or effects    |
|Shaders                |sh_    |--     |--     |
|Shader Functions       |sf_    |--     |--     |

### Scenes

|Asset                  |Prefix |Suffix     |Notes  |
|:---                   |:---:  |:---:      |:---   |
|Map Scene              |lvl_   |--         |All scenes containing maps    |
|Game Logic Scene       |lvl_   |_gameplay  |All scenes containing gamemode specific objects and logic  |
|Menu/UI Scenes         |lvl_   |_ui        |Scenes not containing levels but rather UI and loading |