# For more information about using CMake with Android Studio, read the
# documentation: https://d.android.com/studio/projects/add-native-code.html

cmake_minimum_required(VERSION 3.18.1)

project(jni_pckeyboard)

# Creates and names a library, sets it as either STATIC
# or SHARED, and provides the relative paths to its source code.
add_library( # Sets the name of the library.
             jni_pckeyboard

             # Sets the library as a shared library.
             SHARED

             # Provides a relative path to the source file(s).
             src/main/cpp/org_pocketworkstation_pckeyboard_BinaryDictionary.cpp
             src/main/cpp/dictionary.cpp
             src/main/cpp/char_utils.cpp )

# Searches for a specified prebuilt library and stores the result
# in a variable. CMake includes system libraries in the search path
# by default.
find_library( # Sets the name of the path variable.
              log-lib

              # Specifies the name of the NDK library that CMake should
              # locate.
              log )

# Android 15+ supports 16 KB memory page sizes; align the shared library
# so it also loads on 16 KB page-size devices.
target_link_options(jni_pckeyboard PRIVATE "-Wl,-z,max-page-size=16384")

# Specifies libraries CMake should link to the target library.
target_link_libraries( # Specifies the target library.
                       jni_pckeyboard

                       # Links the target library to the log library
                       # included in the NDK.
                       ${log-lib} )
