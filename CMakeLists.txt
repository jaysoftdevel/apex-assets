relay_compile_facades("${CMAKE_CURRENT_SOURCE_DIR}/assets/glassport/materials")
relay_pack(world "${CMAKE_CURRENT_SOURCE_DIR}/assets/glassport")
relay_pack(game "${CMAKE_CURRENT_SOURCE_DIR}/assets/audio" "${CMAKE_CURRENT_SOURCE_DIR}/assets/type.rlf")
add_custom_target(relay-game-assets-build DEPENDS relay-world-pack relay-game-pack)
