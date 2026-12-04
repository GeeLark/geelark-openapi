The patch SDK is used to generate patch modules, which can be installed onto cloud phones via the patch installation interface, enabling system and app adaptation capabilities. This document applies to Android 14 and Android 16 systems.

Once the patch module is installed, it takes effect in real time—no system source code modification, no device reboot, and no app restart required.

Download the latest version of the SDK and demo： [Click to download](https://germany-upgrade.geelark.com/xposed/GeeLarkXposed.zip "Click to download")


**How It Works**
--------

The patch APK is loaded before the specified process (supports both system and app processes) starts, and it executes its entry method: androidx.app.Entry.appMain or androidx.app.Entry.systemMain.

You can implement your own logic within this method. The SDK provides basic Xposed-style APIs for intercepting and intervening in various methods.

**Prerequisites**
--------


* You need an Android Studio development environment with the Android SDK and NDK installed. Please use the latest versions where possible： [Android Studio website](https://www.android.com/)
* If you need to use the hook API, please first understand the Xposed-style hook API and learn how to use it： [Xposed-api](https://api.xposed.info/reference/de/robv/android/xposed/XposedHelpers.html)

 

**Getting Started**
--------

1. Open Android Studio and create a new Android app project. You can also simply copy the demo project.
2. For hooking apps, please refer to the hookapp project.
```java
public class Entry {

    private static final String TAG = "GeeLarkHookApp";

    public static void appMain(ClassLoader loader, Context context, String appClass, String pkg, String process) {
        Log.d(TAG, "appClass=" + appClass + ", filesDir=" + context.getFilesDir() + ", pid=" + Process.myPid() + ", process=" + process);
        if (process.contains("sandboxed_process")) {
            return;
        }
        if (pkg.equals("com.example.app")) {
            try {
                Log.d(TAG, "do hookTargetApp");
                Class<?> MainActivity = loader.loadClass("com.example.app.MainActivity");
                XSHelpers.findAndHookMethod(MainActivity, "showMessage", String.class, new XC_MethodHook() {
                    @Override
                    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
                        super.beforeHookedMethod(param);
                        Log.d(TAG, "call MainActivity->showMessage arg=" + param.args[0]);
                        param.args[0] = "[GeeLark Hooked] " + param.args[0];
                    }

                    @Override
                    protected void afterHookedMethod(MethodHookParam param) throws Throwable {
                        super.afterHookedMethod(param);
                        Log.d(TAG, "call showMessage return:" + param.getResult());
                    }
                });
                Log.d(TAG, "exit hookTargetApp");
            } catch (Exception e) {
                Log.d(TAG, "hookTargetApp failed:\n" + Log.getStackTraceString(e));
            }
        }
    }
}
```
3. For hooking systemserver, please refer to the hooksystem project.
```java
public class Entry {

    private static final String TAG = "GeeLark_HookSystem";

    public static void systemMain(ClassLoader classLoader, String pkg, String processName) {
        Log.d(TAG, "systemMain pkg=" + pkg + ", pid=" + Process.myPid() + ", process=" + processName);
        hookSystemServer(classLoader);
    }

    private static void hookSystemServer(ClassLoader classLoader) {
        try {
            @SuppressLint("PrivateApi")
            Class<?> timingsTraceAndSlog = classLoader.loadClass("com.android.server.utils.TimingsTraceAndSlog");
            XSHelpers.findAndHookMethod("com.android.server.SystemServer", classLoader, "startCoreServices",
                    timingsTraceAndSlog, new XC_MethodHook() {
                        @Override
                        protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
                            super.beforeHookedMethod(param);
                            Log.d(TAG, "before call startCoreServices");
                        }

                        @Override
                        protected void afterHookedMethod(MethodHookParam param) throws Throwable {
                            super.afterHookedMethod(param);
                            Log.d(TAG, "after call startCoreServices");
                        }
                    });
            Log.d(TAG, "load system hook ok");
        } catch (Exception ex) {
            Log.d(TAG, "hookSystemServer failed:" + Log.getStackTraceString(ex));
        }
    }
}
```
4. **Install the patch**：upload the generated apk (usually under app/build/outputs/apk/) to storage space.
You can call the Upload Temporary File to GeeLark API,
then call the Install Patch API.