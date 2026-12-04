The patch SDK is used to build patch modules. Patch modules can be installed onto cloud phones through the Install Patch API to achieve system and app adaptation. This document applies to Android 12, Android 13, and Android 15.


Once installed, a patch module takes effect immediately. There is **no** need to modify system source code, **no** need to reboot the device, and **no** need to restart the app.


Download the latest SDK and demo: [Click to download](https://germany-upgrade.geelark.com/xposed/latest.zip "Click to download")



**How It Works**
--------


The patch apk is loaded before the app starts in the specified processes (both system and app processes), and its entry method is executed: com.android.hp.Entry.init(Context context, Bundle params)


You can implement your own logic in this method. The SDK provides basic Xposed-style APIs for intercepting and modifying various methods.


**Prerequisites**
--------


* You need an Android Studio development environment with the Android SDK and NDK installed. Please use the latest versions where possible: [Android Studio website](https://www.android.com/)
* If you need to use the hook API, please first understand the Xposed-style hook API and learn how to use it: [Xposed-api](https://api.xposed.info/reference/de/robv/android/xposed/XposedHelpers.html)



**Getting Started**
--------


1\. Open Android Studio and create a new Android app project. You can also simply copy the demo project.


2\. Copy the sdk directory into the **project root directory** (do not change any file inside that directory), and append the following configuration to the build.gradle file in the project root directory:


```config
// Project configuration
ext {
    // Version info for the various android sdk/ndk tools. Using the defaults below is recommended. Use the Android SDK Manager to download the matching sdk/ndk/cmake tools.
    minSdkVersion = 23
    compileSdkVersion = 33
    targetSdkVersion = 33
    buildToolsVersion = "33.0.0"
    javaVersion = JavaVersion.VERSION_1_8
    ndkVersion = "24.0.8215888"
    cmakeVersion = "3.22.1"


    // Path to the sdk directory. In the demo it is the sdk directory under the project root.
    patchSdkDir = "$rootDir/sdk"
    patchGradle = "$patchSdkDir/patch.gradle"
}
```


3\. Modify the **app project's** build.gradle file as follows:


```config
buildscript {
    dependencies {
        classpath fileTree(dir: "$rootProject.ext.patchSdkDir", include: 'agp_*.jar')
    }
}
// Only the configuration below needs to be modified
ext.patch = [
    // Patch id, the unique identifier of the patch. Make sure it does not conflict with others!
    id: "sdktest",
    // Patch version. If 0, it is generated automatically from the current epoch timestamp, e.g. 1696822576
    version: 0,
    // Regex of package names into which the patch may be loaded. If a pkg.txt file exists, this setting is ignored
    targetPattern: '',
    // Patch loading priority. Lower numbers are loaded first. Defaults to 0
    priority: 0,
    // Whether hot loading is supported. Hot loading allows the patch to be loaded, unloaded, and loaded again multiple times within a single process lifetime
    hotpatch: true,
    // Patch description
    description: "patch test demo",
    // Patch owner. You can put your company name here to help with troubleshooting
    owner: "unknown"
]
apply from: "$rootProject.ext.patchGradle"
```


4\. Define the following class in the **app project**: com.android.hp.Entry, and implement the init and deInit methods according to your business requirements


```java
package com.android.hp;


import android.content.Context;
import android.content.pm.PackageInfo;
import android.content.pm.PackageManager;
import android.os.Bundle;
import com.android.server.dexguard.DGLog;
import de.robv.android.xposed.XC_MethodHook;
import de.robv.android.xposed.XposedHelpers;


/**
 * Entry class of the patch module. It must be com.android.hp.Entry.
 * Note: do NOT change the path or the class name of this file!!!
 */
public class Entry {
    private static final String TAG = "Entry";


    /**
     * Called when the patch is loaded. It is invoked:
     * 1. When the process starts.
     * 2. When the process is already running and the patch is installed for the first time or upgraded.
     *
     * @param appContext the application Context of the process
     * @param params additional info, rarely used. Refer to the documentation for details.
     */
    public static void init(Context appContext, Bundle params) {
        // Inside a patch you can use the DGLog utility class to print logs. Mind the log levels.
        DGLog.i(TAG, "init() loaded pkg = %s", appContext.getPackageName());


        // Example 1: intercept the system API used to retrieve app info (android.app.ApplicationPackageManager.getPackageInfoAsUser(String, int, int)) and prevent it from returning the package of com.abc
        try {
            // Obtain the "android.app.ApplicationPackageManager" class via reflection
            Class<?> pmClass = Class.forName("android.app.ApplicationPackageManager", true, appContext.getClassLoader());


            // Use the xposed-api to hook "android.app.ApplicationPackageManager.getPackageInfoAsUser"
            // This method is the underlying implementation of PackageManager.getPackageInfo(), so hooking it here is enough
            // Note: some xposed APIs throw exceptions. Make sure to handle them!!!
            XposedHelpers.findAndHookMethod(pmClass, "getPackageInfoAsUser", String.class, int.class, int.class, new XC_MethodHook() {
                @Override
                protected void afterHookedMethod(MethodHookParam param) throws Throwable {
                    super.afterHookedMethod(param);


                    // Get the package name being queried
                    String pkg = (String) param.args[0];


                    // If the queried package name is "com.abc", throw an exception to hide this app
                    if ("com.abc".equals(pkg)) {
                        DGLog.d(TAG, "hide app %s from %s", pkg, param.method.getName());


                        // Throw NameNotFoundException so it looks like the package is not installed on the device
                        param.setThrowable(new PackageManager.NameNotFoundException(pkg));
                    }
                }
            });


            // Log success
            DGLog.d(TAG, "hide app by pms api success!");
        } catch (Throwable t) {
            // Log any exception that occurs
            DGLog.e(TAG, "init package manager guard error", t);
        }
    }


    /**
     * Called when the patch is uninstalled. It is invoked:
     * 1. When the process has loaded the patch and the patch is then uninstalled.
     *
     * @param appContext the application Context of the process
     * @param params additional info, rarely used. Refer to the documentation for details.
     */
    public static void deInit(Context appContext, Bundle params) {
        DGLog.i(TAG, "deInit() loaded pkg = %s", appContext.getPackageName());
    }
}
```


5\. **Set the covered apps**: write them into the **pkg.txt** file in the **app project directory**, one package name per line. Regex matching is supported. The format is as follows:


```format
# The patch is only loaded in the app processes of the target package names below. Keep the scope as small as possible and target only specific apps.
com.example.abc
com.example.def


# Regex form: matches every package name starting with com.facebook.
com\.facebook\..*


# If you need to intercept system_server, write android
android
```


6\. **Build the patch**: in the **project root directory**, run the following command to generate the patch apk:


```build
# Linux or macOS
./gradlew clean app:assembleRelease


# Windows
gradlew clean app:assembleRelease
```


7\. **Install the patch**: upload the generated apk (usually under app/build/outputs/apk/) to storage space.
You can call the Upload Temporary File to GeeLark API,
then call the Install Patch API.
To check patch installation info, call the Query Patch Installation Status API. The patch id is the one you set in the app project's build.gradle.


![](http://showdoc.geelark.com/server/index.php?s=/api/attachment/visitFile&sign=3a4fe8af5c3adf8f75a7cea908e02ec3)