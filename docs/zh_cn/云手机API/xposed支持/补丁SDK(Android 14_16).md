补丁sdk用于生成补丁模块，可以通过安装补丁接口安装到云手机，实现系统及app适配能力，本文档适用于Android 14、Andorid 16系统。

补丁模块安装后会实时生效，**无需**修改系统源码，**无需**设备重启，**无需**应用重启。

下载最新版本sdk及demo: [点击下载](https://germany-upgrade.geelark.com/xposed/GeeLarkXposed.zip "点击下载")


**工作原理**
--------

补丁apk会在指定进程（支持系统及app进程）app启动前加载，并执行其中的入口方法: androidx.app.Entry.appMain或androidx.app.Entry.systemMain

您可以在这个方法中实现自己的逻辑，sdk会提供基础的Xposed风格的api用于拦截，干预各类方法。

**准备工作**
--------


* 您需要准备一个Android Studio开发环境，并下载Android sdk及ndk，请尽量使用最新版本： [Android Studio官网](https://www.android.com/)
* 如果您需要使用hook-api，请先了解Xposed风格的hook-api，并熟悉如何使用： [Xposed-api](https://api.xposed.info/reference/de/robv/android/xposed/XposedHelpers.html)

 

**开始开发**
--------

1. 打开Android Studio, 创建一个新的Android app项目，这里您可以直接拷贝demo项目。
2. 如hook app请参考hookapp项目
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
3. hook 系统请参考hooksystem项目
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
4. **安装补丁**：将生成的apk（一般在app/build/outputs/apk/目录中）上传到存储空间，
 可调用上传临时文件到GeeLark接口
 然后调用安装补丁接口