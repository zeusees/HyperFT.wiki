#HyperFT编译

##环境准备

这里仅列出我们编译的环境

Android Studio v3.5

CMake:3.6.4

Android SDK Platform-Tools：29.0.3

Android SDK Tools：26.1.1

NDK：r15c

##依赖库

OpenCV：3.4.7 

[OpenCV](https://sourceforge.net/projects/opencvlibrary/files/4.1.1/opencv-4.1.1-android-sdk.zip/download)

ncnn：20190611 bade132

[ncnn](https://github.com/Tencent/ncnn/releases/download/20190611/ncnn-android-lib.zip)

##编译设置

1.设置Android NDK与Android SDK地址

2.修改CMake编译文件，在app/src/main/cpp/下修改CMakeLists.txt文件:
```
include_directories(D:/Wendell/Develop/libs/ncnn-android-lib/include)
include_directories(D:/Wendell/Develop/libs/OpenCV-android-sdk/sdk/native/jni/include)
set(OpenCV_DIR "D:/Wendell/Develop/libs/OpenCV-android-sdk/sdk/native/jni")
set_target_properties(libncnn PROPERTIES IMPORTED_LOCATION D:/Wendell/Develop/libs/ncnn-android-lib/${ANDROID_ABI}/libncnn.a)