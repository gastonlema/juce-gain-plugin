# ------------------------------------------------------------------------------
# GainPlugin: efecto VST3 con JUCE, probado en Linux con Ardour.
#
#   cmake -B build -DCMAKE_BUILD_TYPE=Release
#   cmake --build build
# ------------------------------------------------------------------------------
cmake_minimum_required (VERSION 3.22)
project (GainPlugin VERSION 1.0.0)

set (CMAKE_CXX_STANDARD 17)

set_property (GLOBAL PROPERTY USE_FOLDERS YES)
option (JUCE_ENABLE_MODULE_SOURCE_GROUPS "Mostrar los módulos de JUCE en el IDE" ON)

# JUCE: por defecto lo busca en ../JUCE; si no está, lo descarga de GitHub.
# Otra ruta: cmake -B build -DJUCE_PATH=/ruta/a/JUCE
set (JUCE_PATH "${CMAKE_CURRENT_LIST_DIR}/../JUCE" CACHE PATH "Carpeta de JUCE")

if (EXISTS "${JUCE_PATH}/CMakeLists.txt")
    add_subdirectory ("${JUCE_PATH}" JUCE)
else()
    include (FetchContent)
    FetchContent_Declare (JUCE
        GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
        GIT_TAG        9.0.5
        GIT_SHALLOW    ON)
    FetchContent_MakeAvailable (JUCE)
endif()

# Formatos: VST3 y Standalone (AU solo en macOS)
if (APPLE)
    set (GAIN_FORMATS VST3 AU Standalone)
else()
    set (GAIN_FORMATS VST3 Standalone)
endif()

juce_add_plugin (GainPlugin
    PRODUCT_NAME "GainPlugin"
    COMPANY_NAME "PAS1"
    BUNDLE_ID    "ar.edu.una.pas1.GainPlugin"
    DESCRIPTION  "Gain"

    # Códigos de 4 letras que identifican fabricante y plugin
    PLUGIN_MANUFACTURER_CODE Pas1
    PLUGIN_CODE              Gain

    IS_SYNTH          FALSE
    NEEDS_MIDI_INPUT  FALSE
    NEEDS_MIDI_OUTPUT FALSE

    # TRUE = al compilar, CMake instala el .vst3 automáticamente en ~/.vst3
    # (carpeta que escanean Ardour y otros DAW). No hay que copiar nada a mano.
    COPY_PLUGIN_AFTER_BUILD TRUE

    FORMATS ${GAIN_FORMATS})

juce_generate_juce_header (GainPlugin)

set (SOURCES
    Source/PluginProcessor.h
    Source/PluginProcessor.cpp
    Source/PluginEditor.h
    Source/PluginEditor.cpp)

target_sources (GainPlugin PRIVATE ${SOURCES})
source_group (TREE "${CMAKE_CURRENT_SOURCE_DIR}" FILES ${SOURCES})

target_compile_definitions (GainPlugin PUBLIC
    JUCE_WEB_BROWSER=0
    JUCE_USE_CURL=0
    JUCE_VST3_CAN_REPLACE_VST2=0)

target_link_libraries (GainPlugin
    PRIVATE
        juce::juce_audio_utils
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags)
