(lightly edited copy of raw search results in Visual Studio)

`Status	Code	File	Line	Column	Project	Read/Write	Arguments	Kind	Containing Member	Containing Type	Repository`

`# Resolved`

`Status	Code	File	Line	Column	Project	Read/Write	Arguments	Kind	Containing Member	Containing Type	Repository`
	`WINDOW * newwin(int nlines, int ncols, int begin_y, int begin_x)	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\catacurse.cpp	1268	1							`

`Confirmed reference	std::unique_ptr<WINDOW, curses_full_delete> w(newwin(analysis_height, analysis_width, analysis_offset.y, analysis_offset.x));	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\bionics.cpp	451	49	Cataclysm	Unknown					`

`Confirmed reference	std::unique_ptr<WINDOW, curses_full_delete> w(newwin(VIEW, SCREEN_WIDTH, 0, 0));	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\bionics.cpp	777	48	Cataclysm	Unknown					`

`Confirmed reference	mainwin = newwin(VIEW, SCREEN_WIDTH,0,0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\catacurse.cpp	1264	15	Cataclysm	Unknown					`

`Confirmed reference	WINDOW *newwin(int nlines, int ncols, int begin_y, int begin_x)	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\catacurse.cpp	1268	9	Cataclysm	Unknown					`

`Confirmed reference	WINDOW *newwin(int nlines, int ncols, int begin_y, int begin_x);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\catacurse.h	77	9	Cataclysm	Unknown					`

`Confirmed reference	if (w_terminal == nullptr) w_terminal = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\computer.cpp	105	42	Cataclysm	Unknown					`

`Confirmed reference	WINDOW *w_con = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\construction.cpp	240	18	Cataclysm	Unknown					`

`Confirmed reference	WINDOW *w_head = newwin(TABBED_HEADER_HEIGHT, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\crafting.cpp	683	19	Cataclysm	Unknown					`

`Confirmed reference	WINDOW *w_data = newwin(CRAFTING_WIN_HEIGHT, SCREEN_WIDTH, TABBED_HEADER_HEIGHT, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\crafting.cpp	684	19	Cataclysm	Unknown					`

These three have a common layout (tabbed header).

`Confirmed reference	WINDOW* w = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\defense.cpp	412	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW *w = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\defense.cpp	774	14	Cataclysm	Unknown					`

Not analyzed yet (2020-10-08).  It would be convenient if the alternates (defense, tutorial) didn't use the same save directory as the main game.  [2020-11-19: Defense game, unlike the tutorial, cannot save.]

`Confirmed reference	w_terrain = newwin(VIEW, VIEW, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	72	14	Cataclysm	Unknown					`

`Confirmed reference	w_minimap = newwin(MINIMAP_WIDTH_HEIGHT, MINIMAP_WIDTH_HEIGHT, 0, VIEW);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	74	14	Cataclysm	Unknown					`

`Confirmed reference	w_HP = newwin(VIEW - MINIMAP_WIDTH_HEIGHT - STATUS_BAR_HEIGHT, MINIMAP_WIDTH_HEIGHT, MINIMAP_WIDTH_HEIGHT, VIEW);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	76	9	Cataclysm	Unknown					`

`Confirmed reference	w_moninfo = newwin(MON_INFO_HEIGHT, PANELX - MINIMAP_WIDTH_HEIGHT, 0, VIEW + MINIMAP_WIDTH_HEIGHT);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	78	14	Cataclysm	Unknown`

`Confirmed reference	w_messages = newwin(VIEW - MON_INFO_HEIGHT - STATUS_BAR_HEIGHT, PANELX - MINIMAP_WIDTH_HEIGHT, MON_INFO_HEIGHT, VIEW + MINIMAP_WIDTH_HEIGHT);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	80	15	Cataclysm	Unknown`

`Confirmed reference	w_status = newwin(STATUS_BAR_HEIGHT, PANELX, VIEW - STATUS_BAR_HEIGHT, VIEW);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	82	13	Cataclysm	Unknown					`

Game singleton setup.

`Confirmed reference	WINDOW* w_open = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	169	19	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_death = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	1394	20	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	1935	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	1978	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_list = newwin(VIEW, MAX_FAC_NAME_SIZE, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	2024	19	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_info = newwin(VIEW, SCREEN_WIDTH - MAX_FAC_NAME_SIZE, 0, MAX_FAC_NAME_SIZE);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	2025	19	Cataclysm	Unknown					`

`Confirmed reference	WINDOW *w_missions = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	2099	23	Cataclysm	Unknown`

`Confirmed reference	WINDOW* w_look = newwin(VIEW-SEE, SCREEN_WIDTH-(SEE * 2 + 8), SEE, SEE * 2 + 8);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	3866	19	Cataclysm	Unknown`

`Confirmed reference	std::unique_ptr<WINDOW, curses_full_delete> w_pickup(newwin(SEEY, PANELX - MINIMAP_WIDTH_HEIGHT, 0, VIEW + MINIMAP_WIDTH_HEIGHT));	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	4055	55	Cataclysm	Unknown`

`Confirmed reference	std::unique_ptr<WINDOW, curses_full_delete> w_item_info(newwin(SEEY, PANELX - MINIMAP_WIDTH_HEIGHT, 12, VIEW + MINIMAP_WIDTH_HEIGHT));	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	4056	58	Cataclysm	Unknown`

`Confirmed reference	WINDOW *w = newwin(available.size() + 3, 40, 10, 20);    // \todo implied maximum NPCs VIEW-3	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	4936	15	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* tmp = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\game.cpp	6048	16	Cataclysm	Unknown					`

`Confirmed reference	std::unique_ptr<WINDOW, curses_full_delete> w_inv(newwin(VIEW, SCREEN_WIDTH, 0, 0));	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\inventory_ui.cpp	92	52	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_inv = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\inventory_ui.cpp	152	18	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_ammo = newwin(am.size() + 1, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\item.cpp	944	20	Cataclysm	Unknown					`

* not really, but breakage mode is mitigated by a larger screen.  List of candidate ammo needs to be scrollable.

`Confirmed reference	WINDOW* w = newwin(10, 20, 8, 1);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\iuse.cpp	152	15	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(10, 20, 8, 1);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\iuse.cpp	213	15	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(radio_height, radio_width, (VIEW - radio_height) / 2, (SCREEN_WIDTH - radio_width) / 2);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\iuse.cpp	866	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\newcharacter.cpp	45	14	Cataclysm	Unknown					`

`Confirmed reference	d.win = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\npctalk.cpp	100	10	Cataclysm	Unknown					`

`Confirmed reference	std::unique_ptr<WINDOW, curses_full_delete> w_head(newwin(4, SCREEN_WIDTH, 0, 0));	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\npctalk.cpp	1573	53	Cataclysm	Unknown					`

`Confirmed reference	std::unique_ptr<WINDOW, curses_full_delete> w_them(newwin(21, SCREEN_WIDTH / 2,  4,  0));	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\npctalk.cpp	1574	53	Cataclysm	Unknown					`

`Confirmed reference	std::unique_ptr<WINDOW, curses_full_delete> w_you(newwin(21, SCREEN_WIDTH / 2,  4, SCREEN_WIDTH / 2));	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\npctalk.cpp	1575	52	Cataclysm	Unknown					`

`Confirmed reference	std::unique_ptr<WINDOW, curses_full_delete> w_tmp(newwin(3, 21, 1, 30));	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\npctalk.cpp	1696	54	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(3, win_width, 11, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\output.cpp	298	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(3, win_width, 11, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\output.cpp	327	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(3, SCREEN_WIDTH, 11, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\output.cpp	360	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(3, SCREEN_WIDTH, 11, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\output.cpp	413	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(height + 1, width, int((VIEW - height) / 2),	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\output.cpp	476	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(height, width, 1, 10); // \todo ensure this works even when VIEW<height	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\output.cpp	516	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(height + 1, width, 0, int((SCREEN_WIDTH - width) / 2));	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\output.cpp	586	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(height + 1, width, int((VIEW - height) / 2),	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\output.cpp	640	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w = newwin(height + 1, width, int((VIEW - height) / 2),	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\output.cpp	695	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* const w = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\output.cpp	732	20	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_notes = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\overmap.cpp	738	20	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_map = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\overmap.cpp	1385	18	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_search = newwin(13, 27, 3, 51);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\overmap.cpp	1386	21	Cataclysm	Unknown					`

Magic constant 51 for the overmap display (the width).  Reasonable case this is where the extra width goes.

`Confirmed reference	WINDOW* w_grid    = newwin(VIEW, SCREEN_WIDTH,  0,  0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\player.cpp	1932	22	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_stats   = newwin( 9, VIEW + 1,  2,  0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\player.cpp	1933	22	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_encumb  = newwin( 9, VIEW + 1, 12,  0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\player.cpp	1934	22	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_traits  = newwin( 9, VIEW + 1,  2, VIEW + 2);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\player.cpp	1935	22	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_effects = newwin( 9, VIEW + 1, 12, VIEW + 2);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\player.cpp	1936	22	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_skills  = newwin( 9, VIEW + 1,  2, 2 * VIEW + 4);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\player.cpp	1937	22	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_speed   = newwin( 9, VIEW + 1, 12, 2 * VIEW + 4);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\player.cpp	1938	22	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_info    = newwin( 3, SCREEN_WIDTH, VIEW - 3,  0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\player.cpp	1939	22	Cataclysm	Unknown					`

`Confirmed reference	WINDOW *w = newwin(VIEW - 3, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\player.cpp	2544	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW *wBio = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\player.cpp	2780	17	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* w_target = newwin(SEEY + 1, PANELX - MINIMAP_WIDTH_HEIGHT, SEEY, VIEW + MINIMAP_WIDTH_HEIGHT);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\ranged.cpp	507	21	Cataclysm	Unknown					`

`Confirmed reference	WINDOW *w = newwin(VIEW, SCREEN_WIDTH, 0, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\recent_msg.cpp	45	14	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* const w_grid  = newwin(VIEW, SCREEN_WIDTH,  0,    0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\veh_interact.cpp	41	26	Cataclysm	Unknown					`

`Confirmed reference	w_mode  = newwin(1, SCREEN_WIDTH, 0,    0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\veh_interact.cpp	42	12	Cataclysm	Unknown					`

`Confirmed reference	w_msg   = newwin(winh1 - 1, SCREEN_WIDTH, 1,    0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\veh_interact.cpp	43	15	Cataclysm	Unknown					`

`Confirmed reference	w_disp  = newwin(winh2, winw1,  winy1 + 1, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\veh_interact.cpp	44	15	Cataclysm	Unknown					`

`Confirmed reference	w_parts = newwin(winh2, winw2,  winy1 + 1, winx1 + 1);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\veh_interact.cpp	45	15	Cataclysm	Unknown					`

`Confirmed reference	w_stats = newwin(winh3, winw12, winy2 + 1, 0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\veh_interact.cpp	46	15	Cataclysm	Unknown					`

`Confirmed reference	w_list  = newwin(winh23, winw3, winy1 + 1, winx2 + 1);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\veh_interact.cpp	47	15	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* const w_list = newwin(VIEW, 30, 0,  0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\wish.cpp	9	25	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* const w_info = newwin(VIEW, 50, 0, 30);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\wish.cpp	10	25	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* const w_list = newwin(VIEW, 30, 0,  0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\wish.cpp	157	25	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* const w_info = newwin(VIEW, 50, 0, 30);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\wish.cpp	158	25	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* const w_list = newwin(VIEW, 30, 0,  0);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\wish.cpp	298	25	Cataclysm	Unknown					`

`Confirmed reference	WINDOW* const w_info = newwin(VIEW, 50, 0, 30);	C:\CPP_App.Hg\Cataclysm.RB.merge\Cataclysm.MS.Hg\Cataclysm\wish.cpp	299	25	Cataclysm	Unknown					`
