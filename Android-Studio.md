# Android Studio

## MacOS Big Sur

If using MacOS 11 you will need to disable Android Studio from opening new windows as tabs in order to use the IDE. Run the following command to tell MacOS not to open Android Studio windows as tabs ([ref](https://stackoverflow.com/questions/64480000/androidstudio-crash-on-macos-big-sur-beta)):

```sh
sudo defaults write com.google.android.studio AppleWindowTabbingMode manual
```

Additionally you'll want to make sure you don't make the window full-screen otherwise it will continue to perform poorly.

## Notes

* If you remove the ndkVersion and CMake version fields from build.gradle it will prompt you to install the missing NDK
* `native-lib.so` wasn't being built after cloning the repo, to fix this we right clicked `native-lib.cpp` and selected [Link C++ Project with Gradle](https://developer.android.com/studio/projects/gradle-external-native-builds)