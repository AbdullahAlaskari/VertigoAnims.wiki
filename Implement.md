* [ ] Incomplete item
- [ ] Complete item

Item     | Value| cost
-------- | -----|---
Computer | $1600|10
Phone    | $12  |20
Pipe     | $1   |20

| Column 1 | Column 2      | 3              |
|:--------:| -------------:|:---------------|
| centered | right-aligned | left-aligned   |

|                |ASCII                          |HTML                         |
|----------------|-------------------------------|-----------------------------|
|Single backticks|`'Isn't this fun?'`            |'Isn't this fun?'            |
|Quotes          |`"Isn't this fun?"`            |"Isn't this fun?"            |
|Dashes          |`-- is en-dash, --- is em-dash`|-- is en-dash, --- is em-dash|
|Single backticks|`'Isn't this fun?'`            |'Isn't this fun?'            |
|Quotes          |`"Isn't this fun?"`            |"Isn't this fun?"            |
|Dashes          |`-- is en-dash, --- is em-dash`|-- is en-dash, --- is em-dash|
|Single backticks|`'Isn't this fun?'`            |'Isn't this fun?'            |
|Quotes          |`"Isn't this fun?"`            |"Isn't this fun?"            |
|Dashes          |`-- is en-dash, --- is em-dash`|-- is en-dash, --- is em-dash|
|Single backticks|`'Isn't this fun?'`            |'Isn't this fun?'            |
|Quotes          |`"Isn't this fun?"`            |"Isn't this fun?"            |
|Dashes          |`-- is en-dash, --- is em-dash`|-- is en-dash, --- is em-dash|
|Single backticks|`'Isn't this fun?'`            |'Isn't this fun?'            |
|Quotes          |`"Isn't this fun?"`            |"Isn't this fun?"            |
|Dashes          |`-- is en-dash, --- is em-dash`|-- is en-dash, --- is em-dash|
|Single backticks|`'Isn't this fun?'`            |'Isn't this fun?'            |
|Quotes          |`"Isn't this fun?"`            |"Isn't this fun?"            |
|Dashes          |`-- is en-dash, --- is em-dash`|-- is en-dash, --- is em-dash|

# Textures

|Type                   |Prefix     |Middle     |Suffix     |Example                                |
|:---------------------:|:---------:|:---------:|:---------:|:-------------------------------------:|
|Base Color             |t_         |--         |--         |   tex                                    |
|MOER                   |t_         |--         |_moer      |      tex                                 |
|Ambient Occlusion      |t_         |--         |_ao        |         tex                              |
|Grayscale              |t_         |--         |_gr        |            tex                           |
|2k atlases             |t_         |--         |_hq        |               tex                        |
|Base Color with Alpha  |t_         |--         |_alpha     |                  tex                     |
|Map Texture            |t_         |_map       |--         |                     tex                  |
|Map Texture With Alpha |t_         |_map       |_alpha     |                        tex               |



- Weapon Implementation Checklist
    - Mesh
        - Material
        - Textures
        - Addressables
    - Prefabs
        - FP
        - TP
            - Trigger mono Invoke
        - UI
    - Icons
        - White
            - Weapon Switch
            - Consumable Square
            - KillFeed
        - Render
            - Cons
                - 512 Square
                - 128 Square Small
            - Blueprint Render
    - Scriptables
        - Skin Data
        - Weapon Data
    - Inventory Settings
    - Testing
        - Arsenal
        - Killcam
        - Ingame
            - Equiped Icon
            - First Person
            - Third Person