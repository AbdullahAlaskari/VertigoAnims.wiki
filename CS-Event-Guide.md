# Glossary

- [Workflow](#Workflow)
- [Shared Content](#Shared-Content)
- [Lucky Draw](#Lucky-Draw)
	- [Call to Action](#Lucky-Draw-Call-to-Action)
	- [Lucky Draw Popups](#Lucky-Draw-Popups)
		- [Info Popup](#Info-Popup)
		- [Compensate Popup](#Compensate-Popup)
		- [Notes](#Notes)
- [Event Offer](#Event-Offer)
	- [Showroom](#Showroom)
- [Battlepass](#Battlepass)
	- [BattlePass Popups](#BattlePass-Popups)
		- [Premium Pass](#Premium-Pass)
		- [Battlepass Info](#Battlepass-Info)
		- [Battlepass Level Up](#Battlepass-Level-Up)
- [Card Game](#Card-Game)
	- [Popups](#Card-Game-Popups)
		- [Card Game Popup](#Card-Game-Popups)
			- [Super Zone 30 Info Popup](#Super-Zone-30-Info-Popup)
			- [Super Zone 60 Info Popup](#Super-Zone-60-Info-Popup)
- [Menu](#Menu)
	- [Main Menu](#Main-Menu)
	- [Arsneal](#Arsneal)
- [Popups](#Popups)
	- [Free Consumable Popup](#Free-Consumable-Popup)
- [Splash](#Splash)
- [Album Cover](#Album-Cover)


# Workflow

Event workflow to be adjusted

# Shared Content

|Asset Name                                     |Image			|Size in PX	|
|:---                                           |:---:			|:---:		|
|ui_event_logo_big                              |![][ui_e_l_b]		|512x256	|
|ui_event_logo_small                            |![][ui_e_l_s]		|256x128	|
|ui_game_logo_big                               |![][ui_g_l_b]		|512x64		|
|ui_game_logo_small                             |![][ui_g_l_s]		|256x32		|
|ui_game_logo_b_big                             |![][ui_g_l_b_b]	|256x128	|
|ui_game_logo_b_small                           |![][ui_g_l_b_s]	|128x64		|


[ui_e_l_b]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/ui_event_logo_big.png
[ui_e_l_s]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/ui_event_logo_small.png
[ui_g_l_b]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/ui_game_logo_big.png
[ui_g_l_s]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/ui_game_logo_small.png
[ui_g_l_b_b]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/ui_game_logo_b_big.png
[ui_g_l_b_s]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/ui_game_logo_b_small.png


# Lucky Draw

![ui_l_d_ref][ui_l_d_ref]

> This reference image is 2520x1080px

|Asset Name					|Image				|Size in PX	|
|:---						|:---:				|:---:		|
|ui_lucky_draw_background                       |![ui_l_d_bg][ui_l_d_bg]	|2100x900
|ui_lucky_draw_center_background                |![ui_l_d_c_bg][ui_l_d_c_bg]	|
|ui_lucky_draw_center_[**needle**] [1](#Notes)	|![ui_l_d_c_n][ui_l_d_c_n]	|
|ui_lucky_draw_frame                            |![ui_l_d_f][ui_l_d_f]		|
|ui_lucky_draw_icon                             |![ui_l_d_i][ui_l_d_i]		|
|ui_lucky_draw_logo                             |![ui_l_d_l][ui_l_d_l]		|
|ui_lucky_draw_panel_bottom                     |![ui_l_d_p_b][ui_l_d_p_b]	|

## Lucky Draw Call to Action

![ui_l_d_c_t_a_ref][ui_l_d_c_t_a_ref]   

|Asset Name                                     |Image						|Size in PX	|
|:---                                           |:---:						|:---:		|
|ui_lucky_draw_popup_button_go                  |![ui_l_d_p_b_go][ui_l_d_p_b_go]		|
|ui_lucky_draw_popup_button_x                   |![ui_l_d_p_b_x][ui_l_d_p_b_x]			|
|ui_lucky_draw_popup_call_to_action_background  |![ui_l_d_p_c_t_a_bg][ui_l_d_p_c_t_a_bg]	|

## Lucky Draw Popups

### Info Popup

![ui_l_d_p_i_ref][ui_l_d_p_i_ref]   

|Asset Name                                     |Image				|Size in PX	|
|:---                                           |:---:				|:---:		|
|ui_lucky_draw_popup_background [2](#Notes)    |![ui_l_d_p_bg][ui_l_d_p_bg]	|
|ui_lucky_draw_popup_frame_item                 |![ui_l_d_p_f_i][ui_l_d_p_f_i]	|

### Compensate Popup

![ui_l_d_p_c_ref][ui_l_d_p_c_ref]   

|Asset Name                                     |Image				|Size in PX	|
|:---                                           |:---:				|:---:		|
|ui_lucky_draw_popup_background [2](#Notes)    |![ui_l_d_p_bg][ui_l_d_p_bg]	|

###### Notes
> 1: Name changes within context
> For example: ui_lucky_draw_center_**needle** can become ui_lucky_draw_center_football if that part requires animations, otherwise it will be merged with ui_lucky_draw_center_background and the image will not be exported

> 2: Background is shared between both popups

[ui_l_d_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_ref.png
[ui_l_d_c_t_a_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_popup_call_to_action_ref.png
[ui_l_d_p_i_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_popup_info_ref.png
[ui_l_d_p_c_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_popup_compensate_ref.png

[ui_l_d_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_background.png
[ui_l_d_c_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_center_background.png
[ui_l_d_c_n]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_center_needle.png
[ui_l_d_f]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_frame.png
[ui_l_d_i]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_icon.png
[ui_l_d_l]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_logo.png
[ui_l_d_p_b]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_panel_bottom.png
[ui_l_d_p_b_go]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_popup_button_go.png
[ui_l_d_p_b_x]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_popup_button_x.png
[ui_l_d_p_c_t_a_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_popup_call_to_action_background.png
[ui_l_d_p_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_popup_background.png
[ui_l_d_p_f_i_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_popup_frame_item_background.png
[ui_l_d_p_f_i]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_popup_frame_item.png
[ui_l_d_p_f_i_e]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/lucky_draw/ui_lucky_draw_popup_frame_item_example.png


# Event Offer

![ui_e_p_o_ref][ui_e_p_o_ref]

## Showroom
![ui_e_p_o_s_ref][ui_e_p_o_s_ref]

|Asset Name                                     |Image				|Size in PX	|
|:---                                           |:---:				|:---:		|
|ui_event_popup_offer_background                |![ui_e_p_o_bg][ui_e_p_o_bg]	|
|ui_event_popup_offer_frame_item                |![ui_e_p_o_f_i][ui_e_p_o_f_i]	|
|ui_event_popup_offer_frame_time                |![ui_e_p_o_f_t][ui_e_p_o_f_t]	|
|ui_event_popup_offer_frame_title               |![ui_e_p_o_f_t][ui_e_p_o_f_t]	|
|ui_event_popop_offer_showroom                  |![ui_e_p_o_s][ui_e_p_o_s]	|
|ui_event_popup_offer_button_x                  |![ui_e_p_o_b_x][ui_e_p_o_b_x]	|
|ui_event_popup_offer_button_purchase           |![ui_e_p_o_b_p][ui_e_p_o_b_p]	|
|ui_event_popup_offer_value_tag                 |![ui_e_p_o_v_t][ui_e_p_o_v_t]	|

[ui_e_p_o_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/offer/ui_event_popup_offer_ref.png
[ui_e_p_o_s_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/offer/ui_event_popop_offer_showroom_ref.png

[ui_e_p_o_s]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/offer/ui_event_popop_offer_showroom.png
[ui_e_p_o_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/offer/ui_event_popup_offer_background.png
[ui_e_p_o_b_p]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/offer/ui_event_popup_offer_button_purchase.png
[ui_e_p_o_b_x]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/offer/ui_event_popup_offer_button_x.png
[ui_e_p_o_f_i]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/offer/ui_event_popup_offer_frame_item.png
[ui_e_p_o_f_t]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/offer/ui_event_popup_offer_frame_time.png
[ui_e_p_o_f_t]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/offer/ui_event_popup_offer_frame_title.png
[ui_e_p_o_v_t]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/offer/ui_event_popup_offer_value_tag.png



# Battlepass

![ui_e_bp_ref][ui_e_bp_ref]

|Asset Name					|Image				|Size in PX	|
|:---						|:---:				|:---:		|
|ui_event_battlepass_background			|![ui_e_bp_bg][ui_e_bp_bg]	|2100x900	|
|ui_event_battlepass_menu_status		|![ui_e_bp_m_s][ui_e_bp_m_s]	|		|
|ui_event_battlepass_progress_indicator		|![ui_e_bp_p_i][ui_e_bp_p_i]	|		|


## BattlePass Popups

### Premium Pass

![ui_e_bp_p_p_ref][ui_e_bp_p_p_ref]

|Asset Name                                     |Image					|Size in PX	|
|:---                                           |:---:					|:---:		|
|ui_event_battlepass_popup_premium_background   |![ui_e_bp_p_p_bg][ui_e_bp_p_p_bg]	|
|ui_event_battlepass_popup_premium_button_x     |![ui_e_bp_p_p_b_x][ui_e_bp_p_p_b_x]	|
|ui_event_battlepass_popup_premium_character    |![ui_e_bp_p_p_c][ui_e_bp_p_p_c]	|

### Battlepass Info

![ui_e_bp_p_i_ref][ui_e_bp_p_i_ref]

|Asset Name                                     |Image					|Size in PX	|
|:---                                           |:---:					|:---:		|
|ui_event_battlepass_popup_info_background      |![ui_e_bp_p_i_bg][ui_e_bp_p_i_bg]	|
|ui_event_battlepass_popup_info_button_x        |![ui_e_bp_p_i_b_x][ui_e_bp_p_i_b_x]	|

### Battlepass Level Up

![ui_e_bp_lu_ref][ui_e_bp_lu_ref]

|Asset Name                                     |Image					|Size in PX	|
|:---                                           |:---:					|:---:		|
|ui_event_battlepass_popup_levelup_background   |![ui_e_bp_p_lu_bg][ui_e_bp_p_lu_bg]	|
|ui_event_battlepass_popup_levelup_frame_item   |![ui_e_bp_p_lu_f_i][ui_e_bp_p_lu_f_i]	|




[ui_e_bp_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_ref.png
[ui_e_bp_p_p_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_popup_premium_ref.png
[ui_e_bp_p_i_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_popup_info_ref.png
[ui_e_bp_lu_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_levelup_ref.png

[ui_e_bp_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_background.png
[ui_e_bp_m_s]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_menu_status.png
[ui_e_bp_p_i_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_popup_info_background.png
[ui_e_bp_p_i_b_x]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_popup_info_button_x.png
[ui_e_bp_p_lu_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_popup_levelup_background.png
[ui_e_bp_p_lu_f_i]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_popup_levelup_frame_item.png
[ui_e_bp_p_p_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_popup_premium_background.png
[ui_e_bp_p_p_b_x]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_popup_premium_button_x.png
[ui_e_bp_p_p_c]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_popup_premium_character.png
[ui_e_bp_p_i]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/battlepass/ui_event_battlepass_progress_indicator.png



# Card Game

![ui_e_cg_ref][ui_e_cg_ref]

|Asset Name                                     |Image					|Size in PX	|
|:---                                           |:---:					|:---:		|
|ui_event_cardgame_zone_super_30                |![ui_e_cg_z_s_30][ui_e_cg_z_s_30]	|
|ui_event_cardgame_zone_super_60                |![ui_e_cg_z_s_60][ui_e_cg_z_s_60]	|


## Card Game Popups

### Card Game Popup

![ui_e_cg_p_ref][ui_e_cg_p_ref]

|Asset Name                                     |Image				|Size in PX	|
|:---                                           |:---:				|:---:		|
|ui_event_cardgame_popup_background             |![ui_e_cg_p_bg][ui_e_cg_p_bg]	|


### Super Zone 30 Info Popup

![ui_e_cg_i_30_ref][ui_e_cg_i_30_ref]

|Asset Name                                     |Image          			|Size in PX	|
|:---                                           |:---:          			|:---:		|
|ui_event_cardgame_zone_super_30_info           |![ui_e_cg_z_s_30_i][ui_e_cg_z_s_30_i]	|

### Super Zone 60 Info Popup

![ui_e_cg_i_60_ref][ui_e_cg_i_60_ref]

|Asset Name                                     |Image          			|Size in PX	|
|:---                                           |:---:          			|:---:		|
|ui_event_cardgame_zone_super_60_info           |![ui_e_cg_z_s_60_i][ui_e_cg_z_s_60_i]	|


[ui_e_cg_i_30_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/cardgame/ui_event_cardgame_info_30_ref.png
[ui_e_cg_i_60_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/cardgame/ui_event_cardgame_info_60_ref.png
[ui_e_cg_p_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/cardgame/ui_event_cardgame_popup_background.png
[ui_e_cg_p_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/cardgame/ui_event_cardgame_popup_ref.png
[ui_e_cg_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/cardgame/ui_event_cardgame_ref.png
[ui_e_cg_z_s_30]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/cardgame/ui_event_cardgame_zone_super_30.png
[ui_e_cg_z_s_30_i]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/cardgame/ui_event_cardgame_zone_super_30_info.png
[ui_e_cg_z_s_60]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/cardgame/ui_event_cardgame_zone_super_60.png
[ui_e_cg_z_s_60_i]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/cardgame/ui_event_cardgame_zone_super_60_info.png

# Menu

## Main Menu

![ui_e_m_bg_r_ref][ui_e_m_bg_r_ref]

|Asset Name					|Image					|Size in PX	|
|:---						|:---:					|:---:		|
|t_event_menu_background_render			|![t_e_m_bg_r][t_e_m_bg_r]		|


## Arsneal

![ui_e_m_bg_s_ref][ui_e_m_bg_s_ref]

|Asset Name					|Image					|Size in PX	|
|:---						|:---:					|:---:		|
|t_event_menu_background_studio			|![t_e_m_bg_s][t_e_m_bg_s]		|
|t_event_menu_logo				|![t_e_m_l][t_e_m_l]			|


[ui_e_m_bg_r_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/menu/ui_event_menu_render_ref.png
[ui_e_m_bg_s_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/menu/ui_event_menu_studio_ref.png
[t_e_m_bg_r]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/menu/t_event_menu_background_render.png
[t_e_m_bg_s]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/menu/t_event_menu_background_studio.png
[t_e_m_l]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/menu/t_event_menu_logo.png


# Popups

## Free Consumable Popup

![ui_e_p_r_f_ref][ui_e_p_r_f_ref]

|Asset Name					|Image					|Size in PX	|
|:---						|:---:					|:---:		|
|ui_event_popup_reward_free_background		|![ui_e_p_r_f_bg][ui_e_p_r_f_bg]	|


[ui_e_p_r_f_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/popups/ui_event_popup_reward_free_ref.png
[ui_e_p_r_f_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/popups/ui_event_popup_reward_free_background.png


# Splash

![ui_e_s_ref][ui_e_s_ref]

|Asset Name					|Image					|Size in PX	|
|:---						|:---:					|:---:		|
|ui_event_splash_background			|![ui_e_s_bg][ui_e_s_bg]		|
|ui_event_splash_flare				|![ui_e_s_flare][ui_e_s_flare]		|


[ui_e_s_ref]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/splash/ui_event_splash_ref.png
[ui_e_s_flare]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/splash/ui_event_splash_flare.png
[ui_e_s_bg]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/splash/ui_event_splash_background.png


# Album Cover

|Asset Name					|Image					|Size in PX	|
|:---						|:---:					|:---:		|
|album_cover_deadly_drift			|![a_c_deadly_drift][a_c_deadly_drift]	|1024x1024	|


[a_c_deadly_drift]: https://github.com/AbdullahAlaskari/VertigoAnims/blob/wiki_files/images_event/album/album_cover_deadly_drift.png
