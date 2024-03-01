Assets require the correct naming structure in order to automate mundane tasks such as import settings, Prefab setup and so on.

Each asset type has it’s own prefix. Materials have “m_“, textures have “t_” and so on.

## Base Asset Name

Core Naming Structure

[**AssetTypePrefix**]\_[**AssetName**]\_[**Descriptor**]\_[**OptionalVarientLetterOrNumber**]

> In general, assets will follow this structure. In-depth naming structure and style will be explained in each asset type section.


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

### Animation

|Asset                      |Prefix     |Suffix |Notes  |
|:---                       |:---:      |:---:  |:---   |
|Animator                   |a_         |--     |       |
|Animation Clip             |ac_        |--     |Suffix is based on animation clip type and name ex: _fp, tp    |
|AnimatorControllerOverride |ao_        |--     |       |
|Skinned Mesh               |sk_        |--     |       |
|Animation FirstPerson      |ac_ or sk_ |_fp    |Prefix is based on weither it is a clip or an FBX more details in the sections |
|Animation ThirdPerson      |ac_        |_tp    |       |
|Animation Camera           |ac_        |_cam   |       |
|Animation VictoryPose      |ac_        |_vp    |       |
|Animation VictoryPose      |ac_        |_vp    |       |
|Animation Menu             |ac_        |_menu  |       |
|Empty/Null                 |socket_    |--     |Such as weapon holders and helmet parent   |


## Naming Per Asset


### Characters

Name Template

- File
    - sk\_char\_[**Name**]\_[**ConditionalDescriptor**]
- Folder
    - char\_[**Name**]

<br>

- [**Name**] Character name
    - Tokyo     ==> sk\_char\_**tokyo**
    - Dr Chem   ==> sk\_char\_**dr\_chem**
- [**ConditionalDescriptor**] This is used for skinned mesh or skeleton(Bones) objects of the character to define what that object is
    - Mesh Object ==> sk\_char\_tokyo\_**mesh**
    - Victory Pose ==> sk\_char\_dr\_chem\_**vp**

#### Character Assets breakdown

>In these examples **"sergeant"** is the character's name

|Asset          |Prefix     |Suffix     |Example    |
|:---           |:---:      |:---:      |:---       |
|Mesh           |sk\_       |\_mesh     |**sk\_**char\_sergeant**\_mesh**       |
|Arms           |sk\_       |\_arms\_fp |**sk\_**char\_sergeant**\_arms\_fp**   |
|Victory Pose   |sk\_       |\_anim\_vp |**sk\_**char\_sergeant**\_anim\_vp**   |
|Material High  |m\_        |\_high     |**m\_**char\_sergeant**\_high**        |
|Material Low   |m\_        |\_low      |**m\_**char\_sergeant**\_low**         |
|Texture OPN    |t\_        |\_ao       |**t\_**char\_sergeant**\_ao**          |
|UI Icon        |ui\_icon\_ |--         |**ui\_icon**\_char\_sergeant           |

<br>

#### Character Mesh Naming

- sk\_char\_[**Name**]\_[**ConditionalDescriptor**]\_[**Outline**]\_LOD[**Number**]

- [**Name**] Character name
    - Tokyo     ==> sk\_char\_**_sergeant**
- [**ConditionalDescriptor**] This discribes which mesh is this, this is used alongside the head hair mesh system to hide different parts based on eqipped mask
    - Head No Hair ==> sk\_char\_sergeant\_**none**
    - Head Hair ==> sk\_char\_sergeant\_**full**
- [**Outline**] This identifies the mesh if it is an outline mesh or not. Outline meshes are used in unity to create an outline around the character 
    - Head No Hair ==> sk\_char\_sergeant\_none\_**outline**
    - Head Hair ==> sk\_char\_sergeant\_full\_**outline**
- [**Number**] This is used to specify which LOD is it.
    - Head No Hair ==> sk\_char\_sergeant\_none\_LOD**0**
    - Head Hair ==> sk\_char\_sergeant\_full_LOD**0**

>Note that LOD naming must be ALL UPPERCASE LETTERS such as LOD0, LOD1


|Mesh           |Identifier |Suffix     |Example    |
|:---           |:---:      |:---:      |:---       |
|Body           |sk\_       |\_mesh     |**sk\_**char\_sergeant**\_mesh**       |
|Arms           |sk\_       |\_arms\_fp |**sk\_**char\_sergeant**\_arms\_fp**   |
|Victory Pose   |sk\_       |\_anim\_vp |**sk\_**char\_sergeant**\_anim\_vp**   |
|Material High  |m\_        |\_high     |**m\_**char\_sergeant**\_high**        |
|Material Low   |m\_        |\_low      |**m\_**char\_sergeant**\_low**         |
|Texture OPN    |t\_        |\_ao       |**t\_**char\_sergeant**\_ao**          |
|UI Icon        |ui\_icon\_ |--         |**ui\_icon**\_char\_sergeant           |

<br>

### Weapons

Name Template



- File
    - sk\_[**Type**]\_[**Name**]\_[**ConditionalDescriptor**]
- Folder
    - [**Type**]\_[**Name**]

<br>

- [**Type**] Weapon Type
    - Ranged    ==> sk\_**ranged**\_hunter
    - Primary   ==> sk\_**primary**\_dash
- [**Name**] Weapon name
    - Hunter    ==> sk\_ranged\_**hunter**
    - Dash      ==> sk\_primary\_**dash**
- [**ConditionalDescriptor**] This is used for skinned mesh or skeleton(Bones) objects of the weapon to define what that object is
    - Mesh Object ==> sk\_char\_tokyo\_**mesh**
    - First ==> sk\_char\_dr\_chem\_**vp**

> In these examples **"dash"** is the weapon's name   
> and **"primary"** is the weapon's type

|Asset                  |Prefix |Suffix             |Example    |
|:---                   |:---:  |:---:              |:---       |
|Mesh                   |sk_    |\_mesh             |**sk\_**primary\_dash**\_mesh**
|First Person Animation |sk_    |\_anim\_fp         |**sk\_**primary\_dash**\_anim\_fp**
|Camera Animation       |sk_    |\_anim\_cam        |**sk\_**primary\_dash**\_anim\_cam**
|Third Person Animation |sk_    |\_anim\_tp         |**sk\_**primary\_dash**\_anim\_tp**
|Sprint Animation       |sk_    |\_anim\_sprint\_tp |**sk\_**primary\_dash**\_anim\_sprint\_tp**
|Menu Pose              |sk_    |\_anim\_menu       |**sk\_**primary\_dash**\_anim\_menu**
|Animator Override Cam  |ao_    |\_cam              |**ao\_**primary\_dash**\_cam**
|Animator Override FP   |ao_    |\_fp               |**ao\_**primary\_dash**\_fp**
|Animator Override Menu |ao_    |\_menu             |**ao\_**primary\_dash**\_menu**
|Animator Override TP   |ao_    |\_tp               |**ao\_**primary\_dash**\_tp**
|Animator Override VP   |ao_    |\_vp               |**ao\_**primary\_dash**\_vp**
|Material High          |m_     |\_high             |**m\_**primary\_dash**\_high**
|Material Low           |m_     |\_low              |**m\_**primary\_dash**\_low**
|Texture OPN            |t_     |\_ao               |**t\_**primary\_dash**\_ao**

