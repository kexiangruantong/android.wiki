编译环境，Ubuntu,android.toolchain.cmake
首先将CMake升级到最新版本，比如3.9.1，可以参考：https://blog.csdn.net/u010472607/article/details/76166008
1. 编译jthread-1.3.3
   修改jthread.h和pthread/jthread.cpp
   jthread.h修改：
   #if defined(ANDROID)
     #include <jni.h>
   #endif

  #if defined(ANDROID)
   void JthreadInitVM(JavaVM* vm);
  #endif
   
   jthread.cpp修改
   
#if defined(ANDROID)

namespace {

JavaVM* g_jvm = NULL;

}

void JthreadInitVM(JavaVM* vm) {
  g_jvm = vm;
}

void JthreadDetachFromVM() {
  // Ignore the return value, if the thread is not attached, DetachCurrentThread
  // will fail. But it is ok as the native thread may never be attached.
  if (g_jvm)
    g_jvm->DetachCurrentThread();
}
#endif

 在223行: void *JThread::TheThread(void *param) return NULL之前添加：
 #if defined(ANDROID)
	JthreadDetachFromVM();
#endif

修改根目录下的CMakeLists.txt
cmake_minimum_required(VERSION 3.7)

2. 开始编译
   编译armeabi：
CMAKE_TOOLCHAIN=/home/bronze/Desktop/android-cmake-master
cmake 	-DCMAKE_TOOLCHAIN_FILE=/home/bronze/Desktop/android-cmake-master/android.toolchain.cmake \
	-DANDROID_NDK=${NDKROOT}  \
	-DCMAKE_BUILD_TYPE=Release  \
	-DANDROID_ABI="armeabi"  \
	-DANDROID_NATIVE_API_LEVEL="android-19" \
	-DANDROID_STL="gnustl_static" \
	-DCMAKE_INSTALL_PREFIX="/home/bronze/Documents/android/build/jrtp/arm" \

编译：build_armv7

#!/bin/bash

CMAKE_TOOLCHAIN=/home/bronze/Desktop/android-cmake-master
cmake 	-DCMAKE_TOOLCHAIN_FILE=/home/bronze/Desktop/android-cmake-master/android.toolchain.cmake \
	-DANDROID_NDK=${NDKROOT}  \
	-DCMAKE_BUILD_TYPE=Release  \
	-DANDROID_ABI="armeabi-v7a"  \
	-DANDROID_NATIVE_API_LEVEL="android-19" \
	-DANDROID_STL="gnustl_static" \
	-DCMAKE_INSTALL_PREFIX="/home/bronze/Documents/android/build/jrtp/armeabi-v7a" \
	.

编译arm64：
#!/bin/bash

CMAKE_TOOLCHAIN=/home/bronze/Desktop/android-cmake-master
cmake 	-DCMAKE_TOOLCHAIN_FILE=/home/bronze/Desktop/android-cmake-master/android.toolchain.cmake \
	-DANDROID_NDK=${NDKROOT}  \
	-DCMAKE_BUILD_TYPE=Release  \
	-DANDROID_ABI="arm64-v8a"  \
	-DANDROID_NATIVE_API_LEVEL="android-21" \
	-DANDROID_STL="gnustl_static" \
	-DCMAKE_INSTALL_PREFIX="/home/bronze/Documents/android/build/jrtp/arm64-v8a" \
	.



