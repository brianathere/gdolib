set(gdolib_reqs esp_timer)

if("${IDF_VERSION_MAJOR}.${IDF_VERSION_MINOR}" VERSION_GREATER_EQUAL "5.0")
    list(APPEND gdolib_reqs esp_driver_gpio esp_driver_uart)
else()
    list(APPEND gdolib_reqs driver)
endif()

idf_component_register(SRCS
                            "gdo.c"
                            "gdo_utils.c"
                            "secplus.c"
                       INCLUDE_DIRS
                            "include"
                       REQUIRES
                            ${gdolib_reqs}
)
