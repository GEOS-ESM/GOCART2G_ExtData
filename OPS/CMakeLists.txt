# OPS files go into install/etc
file(GLOB yaml_files CONFIGURE_DEPENDS *.yaml)
if (yaml_files)
  install(FILES ${yaml_files} DESTINATION etc)
endif()
