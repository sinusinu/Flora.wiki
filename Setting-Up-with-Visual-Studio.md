This document assumes that you are using Visual Studio Community 2022.

If you have a different version, some things might be a little bit different but overall process should be the same.

## Creating a Project

1. Open Visual Studio.

2. Create new `Console App` project. Fill out the details.

3. Set Target Framework to `.NET 6.0` or newer.

## Setting Target Platform to x64

###### :warning: Flora strictly supports x64 platform only. If any other platform (including Any CPU) is used, it may cause random crashes and memory corruption.

1. On Solution Explorer, Right click your solution, Click `Properties`.

2. On left pane, Click `Configuration Properties`.

3. Click `Configuration Manager...` on top.

4. On `Active solution platform:`, Click `<New...>`.

5. Select `x64` as the new platform, Set `Copy settings from:` to `<Empty>`, and Press `OK`.

6. On `Active solution platform:`, Click `<Edit...>`.

7. Select `Any CPU` and Click `Remove`.

8. Close out of the property window.

## Adding Flora project reference

1. On Solution Explorer, Right click your solution, Click `Add` → `Existing Project...`.

2. Select `Flora.csproj` file from cloned Flora repository.

3. On Solution Explorer, Right click on `Dependencies` under your project, Click `Add Project Reference...`.

4. Check `Flora`.

5. Click `OK`.

## Copying external libraries

Flora requires external libraries to work properly. These files need to be copied into build folder whenever the project is built.

By using simple post-build event, we can automate copying process.

1. On Solution Explorer, Right click your project, Click `Add` → `New Folder`.

2. Name the new folder `extlibs`.

3. On Solution Explorer, Right click your project, Click `Properties`.

4. Navigate to `Build` → `Events`.

5. Copy-paste this line into `Post-build event`:<br/>
```cmd
xcopy "$(ProjectDir)extlibs\\*.*" "$(TargetDir)" /Y
```

6. Save.

7. Place these files into `extlibs` folder.<br/>
###### :warning: Get 64-bit version of these.

```
SDL2.dll (at least 2.0.18)

SDL2_image.dll (at least 2.0.5)
- libjpeg-9.dll
- libpng16-16.dll
- libtiff-5.dll
- libwebp-7.dll
- zlib1.dll

SDL2_ttf.dll (at least 2.0.15)
- libfreetype-6.dll

soloud_x64.dll (at least 20200207)
```

## All done!

Now you may continue to [[Simple Program]].