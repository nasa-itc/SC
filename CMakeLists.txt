project(CFS_SC C)

set(APP_SRC_FILES
  fsw/src/sc_rtsrq.c
  fsw/src/sc_utils.c
  fsw/src/sc_app.c
  fsw/src/sc_atsrq.c
  fsw/src/sc_state.c
  fsw/src/sc_loads.c
  fsw/src/sc_cmds.c
)

if (CFE_EDS_ENABLED)
  list(APPEND APP_SRC_FILES fsw/src/sc_eds_dispatch.c)
else()
  list(APPEND APP_SRC_FILES fsw/src/sc_dispatch.c)
endif()

# Create the app module
add_cfe_app(sc ${APP_SRC_FILES})

# This permits direct access to public headers in the fsw/inc directory
target_include_directories(sc PUBLIC fsw/inc)

# NOS3: build every table in fsw/tables (ATS 1, RTS 1-64; upstream lists RTS 1-4)
file(GLOB APP_TABLE_FILES RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} fsw/tables/sc_*.c)

add_cfe_tables(sc ${APP_TABLE_FILES})

# If UT is enabled, then add the tests from the subdirectory
# Note that this is an app, and therefore does not provide
# stub functions, as other entities would not typically make
# direct function calls into this application.
if(ENABLE_UNIT_TESTS)
  add_subdirectory(unit-test)
endif()
