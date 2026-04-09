# OPS files go into install/etc
set(yaml_files
  CA2G_GridComp_ExtData.yaml
  DU2G_GridComp_ExtData.yaml
  NI2G_GridComp_ExtData.yaml
  SS2G_GridComp_ExtData.yaml
  SU2G_GridComp_ExtData.yaml
  ACHEM_ExtData.yaml
)
install(FILES ${yaml_files} DESTINATION etc)

add_subdirectory(AMIP)
