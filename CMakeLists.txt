cmake_minimum_required(VERSION 3.10)
project(cFS C)

# Cherche récursivement tous les fichiers .c dans les dossiers existants
# On retire les sous-dossiers vides ou non présents
file(GLOB_RECURSE SOURCES
    "apps/*.c"
    "libs/*.c"
    "osal/*.c"
    "psp/*.c"
    "tools/*.c"
)

# Vérifie que des fichiers ont été trouvés
if(NOT SOURCES)
    message(FATAL_ERROR "No source files found! Check paths in CMakeLists.txt")
endif()

# Crée un exécutable fictif pour que Build Wrapper puisse analyser le code
add_executable(cFS_dummy ${SOURCES})

# Optionnel : compiler sans warnings trop stricts pour SonarCloud
if(MSVC)
    target_compile_options(cFS_dummy PRIVATE /W3)
else()
    target_compile_options(cFS_dummy PRIVATE -Wall -Wextra -Wpedantic)
endif()

# Message de debug pour vérifier les fichiers détectés
message(STATUS "Found ${SOURCES} source files")
