# 1、使用pgk-config获取windows下所有依赖
```
 pkg-config gtk4 --cflags --libs
-ID:/msys64/ucrt64/include/gtk-4.0 -ID:/msys64/ucrt64/include/pango-1.0 -ID:/msys64/ucrt64/include/fribidi -ID:/msys64/ucrt64/include/harfbuzz -ID:/msys64/ucrt64/include/gdk-pixbuf-2.0 -ID:/msys64/ucrt64/include/webp -DLIBDEFLATE_DLL -ID:/msys64/ucrt64/include/cairo -ID:/msys64/ucrt64/include/freetype2 -ID:/msys64/ucrt64/include/libpng16 -ID:/msys64/ucrt64/include/pixman-1 -ID:/msys64/ucrt64/include/graphene-1.0 -ID:/msys64/ucrt64/lib/graphene-1.0/include -mfpmath=sse -msse -msse2 -ID:/msys64/ucrt64/include/glib-2.0 -ID:/msys64/ucrt64/lib/glib-2.0/include -lgtk-4 -lpangocairo-1.0 -lpangowin32-1.0 -lpango-1.0 -lgdk_pixbuf-2.0 -lcairo-gobject -lcairo -lharfbuzz -lvulkan-1.dll -lgraphene-1.0 -lgio-2.0 -lgobject-2.0 -lglib-2.0 -lint
```
对应的task.json任务  
```
{
			"type": "cppbuild",
			"label": "build first gtk4 program",
			"command":"d:/msys64/ucrt64/bin/gcc.exe",
			"args": [
				"-g",
				"${workspaceFolder}/hello-world-gtk.c",
				"-o",
				"D:/msys64/ucrt64/bin/hello-world-gtk.exe",
				"-ID:/msys64/ucrt64/include/gtk-4.0",
				"-ID:/msys64/ucrt64/include/pango-1.0",
				"-ID:/msys64/ucrt64/include/fribidi",
				"-ID:/msys64/ucrt64/include/harfbuzz",
				"-ID:/msys64/ucrt64/include/gdk-pixbuf-2.0",
				"-ID:/msys64/ucrt64/include/webp",
				"-DLIBDEFLATE_DLL",
				"-ID:/msys64/ucrt64/include/cairo",
				"-ID:/msys64/ucrt64/include/freetype2",
				"-ID:/msys64/ucrt64/include/libpng16",
				"-ID:/msys64/ucrt64/include/pixman-1",
				"-ID:/msys64/ucrt64/include/graphene-1.0",
				"-ID:/msys64/ucrt64/lib/graphene-1.0/include",
				"-mfpmath=sse",
				"-msse",
				"-msse2",
				"-ID:/msys64/ucrt64/include/glib-2.0",
				"-ID:/msys64/ucrt64/lib/glib-2.0/include",
				"-lgtk-4",
				"-lpangocairo-1.0",
				"-lpangowin32-1.0",
				"-lpango-1.0",
				"-lgdk_pixbuf-2.0",
				"-lcairo-gobject",
				"-lcairo",
				"-lharfbuzz",
				"-lvulkan-1.dll",
				"-lgraphene-1.0",
				"-lgio-2.0",
				"-lgobject-2.0",
				"-lglib-2.0",
				"-lintl",
			],
			"problemMatcher": [
				"$gcc"
			],
			"group": {
                "kind": "build",
                "isDefault": true
            },
            "detail": "调试器生成的任务。"
		}
```
对应的launch.json任务  
```
 {
            "name": "Run first gtk4 program",
            "type": "cppdbg",
            "request": "launch",
            "program": "D:/msys64/ucrt64/bin/hello-world-gtk.exe",
            "args": [],
            "stopAtEntry": false,
            "cwd": "D:/msys64/ucrt64/bin/",
            "environment": [],
            "externalConsole": false, 
            "MIMode": "gdb",
            "miDebuggerPath": "gdb.exe",
            "additionalSOLibSearchPath": "${workspaceFolder}\\Release",
            "setupCommands": [
                {
                    "description": "为 gdb 启用整齐打印",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "build first gtk4 program",
        },
```
c_cpp_properties.json可以解决部分vscode中找不到文件的问题  
```
{
    "env": {
        "myIncludePath": ["${workspaceFolder}"],
        "myDefines": ["DEBUG", "MY_FEATURE=1"]
    },
    "configurations": [
        {
            "name": "Win32",
            "compilerPath": "d:/msys64/ucrt64/bin/gcc.exe",
            "includePath": ["${myIncludePath}","D:\\msys64\\ucrt64\\include\\gtk-4.0"],
            "intelliSenseMode": "windows-msvc-x64",
            "cStandard": "c17",
            "cppStandard": "gnu++17",
            "browse": {
                "path": ["${myIncludePath}", "${workspaceFolder}"]
            },
            "forcedInclude": [
                "D:/msys64/ucrt64/include/gtk-4.0"
            ]
        }
    ],
    "version": 4
}
```

# 运行
直接运行报错，提示找不到依赖的dll，但可以在D:\msys64\ucrt64下面运行，后面可以参考这个来安装
https://www.datatable.online/zh/blog/002-how-to-deploy-gtk-app-on-windows.html  
注意修改到D:/msys64/ucrt64/bin/目录下就可以进行调试，也就是说所有需要的文件都在这个目录下。  

# 问题
## 使用gogtk时提示找不到pkg_config gobject-introspection-1.0
pacman -S mingw-w64-ucrt-x86_64-gobject-introspection  
注意需要修改系统环境变量PATH，指向对应的bin目录，如D:\msys64\ucrt64\bin  
增加PKG_CONFIG_PATH指向D:\msys64\ucrt64\lib\pkgconfig:D:\msys64\ucrt64\share\pkgconfig  

## pixbuf加载失败
```
错误信息：
(windowshelper.exe:2392): Gtk-WARNING **: 23:49:44.385: Could not load a pixbuf from /org/gtk/libgtk/icons/16x16/status/window-minimize-symbolic.symbolic.png.
This may indicate that pixbuf loaders or the mime database could not be found.
**
Gtk:ERROR:../gtk+-3.24.43/gtk/gtkiconhelper.c:495:ensure_surface_for_gicon: assertion failed (error == NULL): Failed to load C:\msys64\ucrt64\share\icons\Adwaita\16x16/status\image-missing.png: Unrecognized image file format (gdk-pixbuf-error-quark, 3)
initialize_gtk 3.24.43
create_gtk_window
Bail out! Gtk:ERROR:../gtk+-3.24.43/gtk/gtkiconhelper.c:495:ensure_surface_for_gicon: assertion failed (error == NULL): Failed to load C:\msys64\ucrt64\share\icons\Adwaita\16x16/status\image-missing.png: Unrecognized image file format (gdk-pixbuf-error-quark, 3)


解决步骤：
pacman -S mingw-w64-ucrt-x86_64-libpng mingw-w64-ucrt-x86_64-gdk-pixbuf2 mingw-w64-ucrt-x86_64-adwaita-icon-theme-legacy mingw-w64-ucrt-x86_64-adwaita-icon-theme
将C:\msys64\ucrt64\share\icons\AdwaitaLegacy\16x16\status拷贝到C:\msys64\ucrt64\share\icons\Adwaita\16x16\status
export GDK_PIXBUF_MODULE_FILE=C:/msys64/ucrt64/lib/gdk-pixbuf-2.0/2.10.0/loaders.cache
C:\msys64\ucrt64\lib\gdk-pixbuf-2.0目录拷贝到release\lib\C:\msys64\ucrt64\lib
```
