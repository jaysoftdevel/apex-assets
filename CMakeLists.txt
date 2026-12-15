relay_compile_facades("${CMAKE_CURRENT_SOURCE_DIR}/assets/glassport/materials")
relay_pack(world "${CMAKE_CURRENT_SOURCE_DIR}/assets/glassport")
file(GLOB career_assets CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/assets/career/*.glb"
    "${CMAKE_CURRENT_SOURCE_DIR}/assets/career/roster.jpg")
relay_pack(game "${CMAKE_CURRENT_SOURCE_DIR}/assets/audio" "${CMAKE_CURRENT_SOURCE_DIR}/assets/type.rlf" ${career_assets})
add_custom_target(relay-game-assets-build DEPENDS relay-world-pack relay-game-pack)
