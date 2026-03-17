# AMIP files go into install/etc/AMIP
file(GLOB yaml_files CONFIGURE_DEPENDS *.yaml)
if (yaml_files)
  install(FILES ${yaml_files} DESTINATION etc/AMIP)
endif()
