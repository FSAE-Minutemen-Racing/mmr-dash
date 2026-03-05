SET(SOURCES screens/ui_Screen1.c
    screens/ui_Screen2.c
    ui.c
    components/ui_comp_hook.c
    ui_helpers.c
    ui_events.c
    images/ui_img_bg_png.c
    images/ui_img_grid_png.c
    images/ui_img_199084327.c
    images/ui_img_moredots_png.c)

add_library(ui ${SOURCES})
