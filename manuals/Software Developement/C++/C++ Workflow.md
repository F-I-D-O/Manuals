# Introduction
In C++, the workflow and especially the build pipeline is much more complicated than in other languages. Therefore, we start with brief overview of the C++ build pipelines. The following scheme shows the possible build pipelines for C++:

![C++ Workflow](https://fido.ninja/diagrams/Build%20automation.svg)

This guide discusses only some of the build pipelines.

Appart from the build pipeline, we also cover the dependency management. For this, we focus on the dependency manager vcpkg.



# Compiler Toolchains
There are various toolchains available on Windows and Linux, but we limit this guide for only some of them, specifically those which are frequently updated and works great with CLion.


## MSVC (Windows)
[Visual Studio Comunity Edition](https://visualstudio.microsoft.com/cs/vs/)

### Setting up the compiler environment
Most of the time, the compiler environment is set up automatically. However, beware that **failing to setup the MSVC compiler environment can lead to hard to debug errors or silent selection of another compiler!**.

MSVC compiler is automatically set up:

- by Visual Studio and CLion IDEs
- by developer command prompt and developer PowerShell
- anytime when MSBuild is used as build sequencing tool

On the other hand, a typical example of a situation where the compiler environment is not set up is when using a non-developer shell (e.g., PowerShell) and using a non-default build sequencing tool (e.g., Ninja).

To **test if the compiler environment is set up correctly**, we can use call the `cl` command. If the compiler environment is not set up correctly, the command will not be found.

To set up the compiler environment manually, you can use the following commands:
```powershell
$vswhere = "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe"
$vs = & $vswhere -latest -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property installationPath
Import-Module "$vs\Common7\Tools\Microsoft.VisualStudio.DevShell.dll"
Enter-VsDevShell -VsInstallPath $vs -DevCmdArguments '-arch=x64 -host_arch=x64'
```


### Compiler Flags
[Reference](https://learn.microsoft.com/en-us/cpp/build/reference/compiler-options-listed-alphabetically)

Compilar flags for MSVC may start with either `/` or `-`, i.e. the compiler flag `/O1` is the same as `-O1`. The most common flags are:

- Optimization level: Specify the optimization level of the binary. There are either:
	- [high-level options](https://learn.microsoft.com/en-us/cpp/build/reference/o1-o2-minimize-size-maximize-speed):
		- `/O1`: optimize size
		- `/O2`: optimize speed
	- or more detailed low-level options:
		- [`/Ob`](https://learn.microsoft.com/en-us/cpp/build/reference/ob-inline-function-expansion): specified with level option immediately after the `/Ob` flag, e.g., `/Ob2`. Controls inlining. Options:
			- `0`: Disable inlining.
			- `1`: Only function marked with `inline` and class member functions defined in the class declaration are inlined.
			- `2`: Any function can be inlined.
			- `3`: Like `2`, but more aggressive inlining.
- [Preprocessor definitions](https://learn.microsoft.com/en-us/cpp/build/reference/d-preprocessor-definitions): syntax `/D[ ]<macro>[=<value>]`, e.g., `/D WIN32` or `/DWIN32`. Frequently used macros are:
	- `NDEBUG`: disable asserts and debug only code
	- `WIN32`: historical macro for signaling that the code is compiled for Windows. Only lagacy code should use this macro. However, it is still set by CMake for compatibility reasons in any Windows build scripts.
	- `_WINDOWS`: historical macro for signaling that the executable is a Windows GUI application. Only lagacy code should use this macro.
- [Source file type specification](https://learn.microsoft.com/en-us/cpp/build/reference/tc-tp-tc-tp-specify-source-file-type?view=msvc-170)
	- `/Tc`: C source file
	- `/Tp`: C++ source file
	- `/TC`: Apply `/Tc` to all specified source files
	- `/TP`: Apply `/Tp` to all specified source files
- [Standard library linking](#setting-up-the-correct-crt-with-msvc) (`/MD`, `/MT`, ...)
- [Warning levels](https://learn.microsoft.com/en-us/cpp/build/reference/compiler-option-warning-level?view=msvc-180), typically best to set to `/Wall`, which enables all warnings.
	- to disable certain warnings, we can use `/wd<warning number>`, e.g., `/wd4244` to disable the warning `C4244`.
- [`/bigobj`](https://learn.microsoft.com/en-us/cpp/build/reference/bigobj-increase-number-of-sections-in-dot-obj-file): increase the maximum number of sections in the `.obj` file from `2^16` to `2^32`. This is typically required only for code with heavy template usage. This flag can resolve the compiler error `C1128`.
- [`/EH`](https://learn.microsoft.com/en-us/cpp/build/reference/eh-exception-handling-model): exception handeling flags. Its options are typed directly after the `/EH` flag, e.g., `/EHa` for asynchronous exception handling. Options are:
	- `c`: Only effective if `s` is also specified. If effective, the compiler assumes `extern C` functions to never throw C++ exceptions.
	- `s`: Enables C++ stack unwinding for C++ exceptions. Catches only standard C++ exceptions.
- [`/FS`](https://learn.microsoft.com/en-us/cpp/build/reference/fs-force-synchronous-pdb-writes): force synchronous PDB writes
- [`/I<dir>`](https://learn.microsoft.com/en-us/cpp/build/reference/i-additional-include-directories): Add `<dir>` to the list of directories to search for include files.
- [`/nologo`](https://learn.microsoft.com/en-us/cpp/build/reference/nologo-suppress-startup-banner-c-cpp): do not print the copyright banner and information messages
- [`/openmp`](https://learn.microsoft.com/en-us/cpp/build/reference/openmp-enable-openmp-2-0-support): enable OpenMP 2.0 support
- [`/std`](https://learn.microsoft.com/en-us/cpp/build/reference/std-specify-language-standard-version): specify the language standard version. Specified as `/std:<option>`. Typically, we want to set this to `/std:c++latest` to use the latest C++ standard.
- [`/utf-8`](https://learn.microsoft.com/en-us/cpp/build/reference/utf-8-set-source-and-execution-character-sets-to-utf-8): set the source and execution character sets to UTF-8
- [`/Zc`](https://learn.microsoft.com/en-us/cpp/build/reference/zc-conformance) Specify the MSVC-specific compiler behavior (Conformance). Specified as `/Zc:<option>`. Common options are:
	- [`Zc:__cplusplus`](https://learn.microsoft.com/en-us/cpp/build/reference/zc-cplusplus): Changes the value of `__cplusplus` preprocessor macro based on the supplied `/std` option.
- [`@<file>`: Response files](https://learn.microsoft.com/en-us/cpp/build/reference/at-specify-a-compiler-response-file): basically reads the `<file> and applies the options specified in it to the compiler.


## GCC (Linux/WSL)

### Installation

1. If on Windows, [Install the WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) first (WSL 2)
2. check if GCC is installed by typing `gcc --version`

If GCC is not installed:

1. `sudo apt-get update`
3. `sudo apt-get upgrade`
4. `sudo apt-get install gcc-<version>`

### g++
`g++` is the main executable for the GCC compiler. It is both a compiler and a wrapper for the linker. Typical usage is:

- `g++ -o <output file> <cpp files and library files>`: compilation and linking 
- `g++ -c <cpp files>`: compilation only
- `g++  -o <output file> <object files and library files>`: linking only

Other frequently used flags are:

- `-g`: include debug information
- `-l<library>`: link the library named `lib<library>`. Unlike direct library specification, here the linkers searches for the library in standard directories.


## LLVM (Linux/WSL)

- [Clang Homepage](https://clang.llvm.org/)
- [LLVM Homepage](https://llvm.org/)
- [CLang Wikipedia](https://en.wikipedia.org/wiki/Clang)
- [LLVM Wikipedia](https://en.wikipedia.org/wiki/LLVM)

The LLVM is a set of tool consisting of a multi-language compiler toolchain and related tools, and a [compiler frontend](https://en.wikipedia.org/wiki/Compiler#Front_end) for C and C++ (Clang).

In Windows, we can insall LLVM separately, or as and extension to Visual Studio. Separate installation:
```powershell
winget install --id LLVM.LLVM --exact
```


### Compilation Database

- [Format Specification](https://clang.llvm.org/docs/JSONCompilationDatabase.html)
- [Tutorial for setting up a compilation database](https://clang.llvm.org/docs/HowToSetupToolingForLLVM.html)

Many LLVM tools need a **compilation database** to understand how the project is built. Typically, this is a `compile_commands.json` file. Ths file can be automatically generated by CMake if we set the [`CMAKE_EXPORT_COMPILE_COMMANDS` variable](https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html) to `ON`.


## MSYS2 (Windows)

- [download](https://www.msys2.org/)
- follow the installation guide on the homepage
- install MinGW64 using: `pacman -S mingw-w64-x86_64-gcc`


## Detecting the Compiler Toolchain in Build Scripts
For this each compiler toolchain provides a set of macros that are specific to the toolchain. Moreover, we can typically detect the toolchain version and some other toolchain-specific information.

[Macros for each compiler toolchain](https://sourceforge.net/p/predef/wiki/Compilers/)



# Build Sequencing Tools
Build sequencing tools (sometimes called build systems) are tools that takes a build script as an input, and calls several compiler toolchain tools like compiler or linker, to generate the final executable.


## Make
Most of the time, make scripts should not be written manually, but generated by build script generators like CMake. Therefore, here, we describe the structure of make scripts as they are generated by CMake. The structure is:

- `Makefile`: the main file that contains the rules for building the project
- `CMakeFiles`: a directory containing the files referenced in the `Makefile`
	- `<target name>.dir` directory for each target
		- `link.txt`: the file containing the linking command

## MSBuild
The MSBuild XML-based build sequencing tool. As it is a multi-language tool, it is described in a [separate manual](../Common.md#msbuild). Only the C++ specifc things are described here.

The MSBuild scripts are typically generated by CMake or directly by Visual Studio. The main file for each target, the *project file*, is named `<target name>.vcxproj` file.

All source files for compilation are listed as `<ClCompile>` elements under the `ItemGroup` element. These elements contain all properties for the compilation (e.g., language standard, runtime library, etc.)

Besides that, there can be other elements:

- `<ResourceCompile>`:
	- `<PreprocessorDefinitions>`: the preprocessor definitions used for the target. These are introduced either by the target itself or by the dependencies.
- `<Link>`: contains the properties for the linking of the target (e.g., the libraries to link, the output file, etc.)


### Troubleshooting

`Cannot read Module Dependencies file test_run .dir\Debug\common.cpp.module.json: Index was outside the bounds of the array. The build order might be incorrect.`

This error is caused by the MSBuild that does not support translation units with the same name when the module scan is enabled (which is the default in CMake).

To fix it, the easiest way is to disable the module scan for the target:
```cmake
set_target_properties(<target name> PROPERTY CXX_SCAN_FOR_MODULES OFF)
```


## Ninja

- [Home](https://ninja-build.org/)
- [Wikipedia](https://en.wikipedia.org/wiki/Ninja_(build_system))

Ninja is a relatively new build system that is design to use machine generated files as input (e.g., CMake generated). It focuses on speed and efficiency, making it suitable for large projects with complex build dependencies.


# CMake

Installation:

- Windows: Install CMake from [https://cmake.org/download/](https://cmake.org/download/)
	-  if your CMake is too old (e.g. error: “CMake 3.15 or higher is required”), update CMake (same as new install)
- Linux:
	-   If cmake is installed already, uninstall it!
	-   Do not use the cmake from linux repositories!!
	-   Download CMake `sh` installer from [https://cmake.org/download/](https://cmake.org/download/)
	-   install:
		1. `sudo chmod +x <INSTALLER>`
		2. `sudo <INSTALLER>`
		3. `sudo rm <INSTALLER>`
	-   add CMake executable to path

Other details about CMake can be found in the [CMake Manual](CMake%20Manual.md).



# vcpkg
For detailed information about vcpkg, see the [vcpkg Manual](vcpkg%20Manual.md).



# IDE

## CLion

### Configuration

#### Set default layout
`Window` -> `Layouts` -> `Save changes in current layout`


#### Set up the new Nova engine
The new Nova engine is a new CLion's engine that is faster and have more features. It is the engine that is used in Visual Studio Resharper C++ plugin. To enable it, go to `settings` -> `Advanced Settings` and under `CLion` check the `Use the ReSharper C++ language engine (CLion Nova)`.

Apart from the new features, the Nova engine can prevent some false errors that are caused by the clangd engine used by the old CLion engine.


#### Set up new surround with template
In CLion, there are two types of surround with templates: `surrond with` and `surround with live template`. The first type use simple predefined templates and cannot be modified. However, the second type can be modified and new templates can be added. 


#### Clang-Tidy Configuration

- [Clang-Tidy Section](#clang-tidy)
- [CLion default configuration specification](https://youtrack.jetbrains.com/articles/CPP-A-90276519/Clang-Tidy-in-CLion-default-configuration)

To **specify the active Clang-Tidy checkers**:

1. Go `Settings` -> `Inspections` -> `C/C++` -> `Static Analysis Tools` -> `Clang-Tidy`. 
1. In `Options`, click the pencil icon next to the text field with the list of checkers.
1. Check or uncheck the checkboxes to enable or disable the checkers.

### Toolchain configuration
Go to `settings` -> `Build, Execution, Deployment` -> `toolchain`, add new toolchain and set:

- Name to whatever you want
- The environment should point to your toolchain:
    - MSVC: `C:\Program Files (x86)\Microsoft Visual Studio\2019\Community`
    - MSYS: `C:\MSYS2`
    - WSL: From the drop-down list, choose the environment you configured for using with CLion in the previous steps
    - Credentials (WSL) click to the setting button next to the credentials and fill
    - host: `localhost`
    - port: `2222`
    - user and password according to your WSL system credentials
- Architecture (non WSL): amd64
- CMake: `C:\Program Files\CMake\bin\cmake.exe`, for WSL, leave it as it is
- other fields should be filled automatically

#### Multiple WSL toolchains
When using multiple WSL toolchains, we need to manually set the compilers. To do so, fill also the `C Compiler` and `C++ Compiler` fields in the toolchain settings with the path to the compiler executable.


### Project configuration
Most project settings resides (hereinafter *Project settings*) in `settings` -> `Build, Execution, Deployment` -> `CMake`. For each build configuration, add a new template and set:

- `Name` to whatever you want
- `Build type` to `debug`
- To `Cmake options`, add:
    - path to vcpkg toolchain file:
        - Linux: `-DCMAKE_TOOLCHAIN_FILE=/opt/vcpkg/scripts/buildsystems/vcpkg.cmake`
        - Windows: `-DCMAKE_TOOLCHAIN_FILE=C:/vcpkg/scripts/buildsystems/vcpkg.cmake`
    - Set the correct vcpkg triplet
        - MSVC:   `-DVCPKG_TARGET_TRIPLET=x64-windows`
        - MinGW:  `-DVCPKG_TARGET_TRIPLET=x64-MinGW`
        - Linux: `-DVCPKG_TARGET_TRIPLET=x64-linux`

#### WSL extra configuration
The CLion does not see the WSL's environment variables (as of 2023-03, see [here](https://intellij-support.jetbrains.com/hc/en-us/community/posts/5633934229906-Programs-cannot-get-environment-variables-from-wsl)). To fix it, go to *Project settings* and set add the necessary environment variables to `Environment` field. 

#### Configuring only some CMake profiles
When we click on the CMake reconiguration button, all profiles are reconfigured. Unfortunately, there is no way how to configure only some profiles. To work around this, we can deactivate the profiles we do not want to configure. To do so:

1. go to `settings` -> `Build, Execution, Deployment` -> `CMake` 
1. select the profile you want to deactivate
1. uncheck the `Enable profile` checkbox located at the top of the profile settings


### Running tests
CLion has a built-in support for certain test frameworks, e.g., Google Test. In addition to running the whole test target, we can run each individual test by clicking the test icon next to the first line of the test function.

Note that **bare ctest tests are not supported**. To run them, use the CLion terminal to run the `ctest` command.


### Linting
The only linting tool built into CLion is [Clang-Tidy](#clang-tidy) (see also the [configuration section](#clang-tidy-configuration)), but it unfortunatelly does not support custom checks.

A paid option is to use the [IntelliJ Qodana](https://www.jetbrains.com/qodana/) tool, but that one costs $5 per user per month and the checks are performed in cloud, not in the IDE.

Finally, it is not even possible to automatically run custom tools on file change, or pre-build.


### Troubleshooting

#### Editor reports errors despite the code compiles in all compilers
This can be caused by the clangd engine used by the old CLion engine. To fix it, enable the new Nova engine.

#### Editor actions are not available, `Ctrl + click` does nothing

1. check whether the "Go to Reference" action is triggered. If there is a tooltip claiming no references, go to next step. Otherwise, the problem is in the keymap
1. check the right side of the status bar (bottom right corner of the editor). There should be an indicator in the format of `C++ | <target name> | <debugging configuration>`. If there is another indicator, CLion does not know the context of the project. Probably, the project configuration needs to be fixed




## Visual Studio

### Installation

1. Install Visual Studio
2. Open/Create a CMake project
3. Install ReSharper C++

### Setting Synchronization

1. Sign-in in Visual Studio using a Mictosoft account. [A lot of settings should be synchronized automatically](https://docs.microsoft.com/en-us/visualstudio/ide/synchronized-settings-in-visual-studio?view=vs-2022).
2. Apply the layout: `Window` -> `Apply Window Layout` -> `<Layout Name>`
3. Sync ReSharper settings: you can share the file: `%APPDATA%\JetBrains\Shared\vAny\` (`~\AppData\Roaming\JetBrains\Shared\vAny\`). 
	- This does not work good though as the files are changed on both sides constantly.
	- unfortunately, as of 01/2023, there is no good way how to share resharper settings
4. Install roamed plugins

### IDE Configuration

1. [Add 120 char guideline](https://marketplace.visualstudio.com/items?itemName=PaulHarrington.EditorGuidelines)
	- install the extension 
	- add the guideline in command window: `Edit.AddGuideline 120`
	- if there is an error *extension ... did not load properly*, you need to install the *developer analytic tools* package to the Visual Studio:
		- Visual Studio Installer -> `modify`
		- Go to the `Individual Components` tab
		- search for the extension and select it
		- proceed with the Visual Studio Modification
1. If you need to use the system CMake, configure it now (described below)
1. If you use `*.tpp` file, configure a support for them (described below).


#### Enable template implementation files (`.*tpp`) syntax highlighting:

-   Go to `Tools` -> `Options` -> `Text Editor` -> `File Extension`
-   select Microsoft Visual C++
-   write `tpp` to the field and click add
-   (reopen the file to see changes)

#### To Change the Build Verbosity

1. Go to `Tools` -> `Options` -> `Projects and Solutions` -> `Build and Run`
2. Change the value of the MSBuild project build output verbosity.

#### Other Configuration

- show white spaces: `Edit` -> `Advanced` -> `View White Space`.
- configure indentation: described [here](https://docs.microsoft.com/en-us/visualstudio/ide/reference/options-text-editor-all-languages-tabs?view=vs-2022)


### Project Specific Configuration and Build Settings
[Official documentation](https://learn.microsoft.com/en-us/cpp/build/cmake-presets-vs?view=msvc-170)

Most project specific settings relates to CMake and should be set using [CMake Presets](CMake%20Manual.md#cmake-presets).

#### Configure Visual Studio to use system CMake:

- Go to `Project` -> `CMake Settings`
- it should open the `CMakeSettings.json` file
- Scroll to the bottom and click on `show advanced settings`
- Set the CMake executable to point to the `cmake.exe` file of your system CMake

#### Old Project Specific Settings Using `CMakeSettings.json`
We can open the build setting by right click on `CMakeList.txt` -> `Cmake Settings`

To configure configure vcpkg toolchain file: Under `General`, fill to the `Cmake toolchain file` the following: `C:/vcpkg/scripts/buildsystems/vcpkg.cmake`

To configure the enviromental variable, edit the `CmakeSettings.json` file directly. The global variables can be set in the `environments` array, the per configuration ones in `<config object>/environments` ([exmaple](https://devblogs.microsoft.com/cppblog/set-environment-variables-for-debug-launch-and-tools-with-cmake-and-open-folder/)).


### Launch Setting
The launch settings determins the launch configuration, most importantly, the run arguments. To modify the run arguments:
 1. open the `launch.vs.json` file:
	- use the context menu:
			-   Right-click on `CMakeLists.txt` -> `Add Debug Configuration`
			-   select `default`
	- or open the file directly, it is stored in `<PROJECT DIR>/.vs/`
2.   in `launch.vs.json` configure:
		- `type`: `default` for MSVC or `cppgdb` for WSL
		- `projectTarget`: the name of the target (executable)
		- `name`: the display name in Visual Studio
		- `args`: json array with arguments as strings
			- arguments with spaces have to be quoted with escaped quotes
3.  Select the launch configuration in the drop-down menu next to the play button

If the configuration is not visible in the drop-down menu, double-check the `launch.vs.json` file. The file is not validated, so it is easy to make a typo. If there is any problem, insted of an error, the launch configuration is not available. The following problems are common:

- syntax error in the json (should be marked by red squiggly line)
- typo in the target name

Other launch.vs.json options:

- `cwd`: the working directory

[Microsoft reference for `launch.vs.json`](https://learn.microsoft.com/en-us/cpp/build/launch-vs-schema-reference-cpp?view=msvc-170)

### WSL Configuration
For using GCC 10:

- go to `CmakeSettings.json` -> `CMake variables and cache`
- select `show advanced variables checkbox`
- set `CMAKE_CXX_COMPILER` variable to `/usr/bin/g++-10`


### Determine Visual Studio version
At total, [there are 5 different versionigs related to Visual Studio](https://blog.knatten.org/2022/08/26/microsoft-c-versions-explained/). 

The version which the [compiler support table](https://en.cppreference.com/w/cpp/compiler_support) refers to is the version of the compiler (`cl.exe`).
we can find it be examining the compiler executable stored in `C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.34.31933\bin\Hostx64\x64`.

### Troubleshooting

#### Cannot regenerate Cmake cache
go to `./vs` and look for file named `CmakeWorkspaceSettings`. It most likelz contains a line with `disable = true`. Just delete the file, or the specific line.


#### No cmake or build or run targets recognized.
This can be due to a wrong cmake configuration. Some non-typical CMake configurations supported by build sequencing tools may not be supported by Visual Studio. Therefore, make sure that the CMake configuration, typically defined by CMake presets is as expected. Especially, check that build type is specified in both configure and build presets (see [Making presets ready for both single and multi-configuration generators](./CMake%20Manual.md#making-presets-ready-for-both-single-and-multi-configuration-generators) .


## Visual Studio Code
In VS Code, the C++ support is provided by multiple extensions.


### CMake support
The CMake support extension is provided by the [CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools) extension. To run the configuration or other CMake tasks, open the newly installed CMake view.

By default, the CMake extension uses [CMake presets](./CMake%20Manual.md#cmake-presets) to configure the project. Note that if you create preset files, you may need to restart VS Code for them to be loaded.

The root build directory is `out/build/<configuration name>`.

To switch between build presets, click the edit button next to the build preset in the CMake view.

To use CMake without presets, go to the extension settings and set `CMake: Use CMake Presets` to `never`.


#### Setting the toolchain file
Unfortunately, VS Code does not support batch script CMake shims. Therefore, to set the vcpkg toolchain file, it is best to edit the extension settings, so that the toolchain file is set for all projects:

1. Go to the extension settings,
1. Set `Cmake: CMake Path` to the path to the CMake executable.
1. Set `Cmake: Configure Args` to the following:
1. Add argument `--toolchain`
1. Add argument with the path to the vcpkg toolchain file


### Run and Debug Configuration
[C++ Extension Documentation](https://code.visualstudio.com/docs/cpp/config-msvc)

The type of the configuration for MSVC is `cppvsdbg`. In addition to [standard required properties](../Common.md#launchjson-file), we need to set the `cwd` property.



## Cursor
For Cursor, the situation is almost the same as for VS Code. Important differences:

- The main, but important difference is that **Cursor does not support the Visual Studio Debugger** (cppvsdbg) [[source]](https://forum.cursor.com/t/new-in-house-extensions-c-c-ssh-devcontainers-wsl-python/94531?utm_source=chatgpt.com), [[source 2]](https://forum.cursor.com/t/are-there-any-plans-to-support-the-cppvsdbg-type-in-the-future/7304). Therefore, Cursor is hardly usable as the all-in-one IDE for C++, it has to be used in combination with another IDE.
- Cursor does not have a built-in IntelliSense. Instead, it relies on [clangd](https://clangd.llvm.org/) to provide the functionality.
- Cursor does not have the Microsoft C++ Extension enabled. Instead, it has another C++ extension from Anysphere. This is the only C++ extension that needs to be installed manually, as it installs automatically:
    - the [CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools) extension
	- the [clangd](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd) extension
	- the [CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb) extension


### Call the MSVC compiler from Cursor
To partially overcome this limitation, we can at least run the program without debugger as a task:

```json
"tasks": [
	{
		"label": "Run DC 3-minute instance",
		"type": "process",
		"command": "${command:cmake.launchTargetFilename}",
		"options": {
			"cwd": "${command:cmake.launchTargetDirectory}"
		},
		"args": [
			"--instance", 
			"C:/Google Drive AIC/My Drive/AIC Experiment Data/DARP/Instances/DC/instances/start_18-00/duration_01_min/max_delay_03_min"
		],
		"problemMatcher": []
	}
]
```

Here the executable is defined by:

- `${command:cmake.launchTargetFilename}`: the executable
- `${command:cmake.launchTargetDirectory}`: the path to the build bin directory

Both these variables are defined by the CMake Tools extension.

### Troubleshooting

#### The `Ctrl + click` on a function call does not open the definition
Unlike in VS Code, Cursor does not have a built-in IntelliSense. Instead, it relies on [clangd](https://clangd.llvm.org/) to provide the functionality. To conclude what is wrong, first try to reset the clangd server:

1. `View` -> `Command Palette`
1. type `clangd: Restart language server`



# Linters

## Clang-tidy

- [official documentation](https://clang.llvm.org/extra/clang-tidy/)
- [list of checks](https://clang.llvm.org/extra/clang-tidy/checks/list.html)

Clang-tidy is a linter that is part of the LLVM project. It contains a lot of checks sorted into categories.

In Linux, clang-tidy can be **installed** separately from the rest of the LLVM toolchain (package name `clang-tidy`). In Windows, we have to either install the full LLVM, or install clang-tidy as a Python tool (e.g., via `pip install clang-tidy`).

**Usage:**

```bash
clang-tidy [options] -p <build-path> <source-files>
```

For the clang-tidy to work correctly, the `<build-path>` should point to the directory containing the `compile_commands.json` (see [Compilation Database](#compilation-database) for more details).

Important parameters:

- `--checks <checks>`: specify the checks to be performed. Can only be ommited if checks are specified in a configuration file


### Configure the checks

Clang-tidy checks are configured using three methods (from lowest to highest priority):

- Built-in checks: these are the checks that come with clang-tidy by default. Confusingly, these can differ base on a specific version and build of clang-tidy.
	- to see the list of built-in checks, run `clang-tidy --list-checks`
- `.clang-tidy` configuration file: Clang-tidy search for it from the source file's directory upwards to the root of the filesystem.
- `--checks <checks>`: command line option to specify the checks


### Limitations
Unfortuantelly, **there is no way how to develop cross-platform custom checks without recompiling LLVM**.

### Possible problems with individual checks

- `readability-misleading-indentation`: This can be sometimes triggered if tabs and spaces are mixed in the code. The indentation may look completely fine, until we display the whitespace characters.


### Troubleshooting

#### `error: no such file or directory: '<obj file path>.modmap'`
This error occurs when the compiler cannot find the module map file for a C++ module. If you don't use C++ modules, set `CMAKE_CXX_SCAN_FOR_MODULES` to `OFF`.



# Typical directory structure
The typical directory structure for a C++ project is as follows:

- `data`: the directory containing the data files, including test data and default configuration files
- `include`: the directory containing public header files
    - this directory is for the headers that are meant to be included by other projects. Typically, only library projects have this directory
    - the projects own headers should be in the `include/<project name>` directory to mimic the installation directory structure
- `install`: the directory containing the installation scripts. Only needed for library projects or projects that are meant to be distributed
- `port`: the directory containing the vcpkg port files. Only needed for libraries that are meant to be distributed via vcpkg
- `src`: the directory containing the source files and private headers
- `test`: the directory containing the test files
- `<various build dirs>`: the directories containing the build files.

The root directory typically contains the following files:

- `.gitignore`: the git ignore file
- `CMakeLists.txt`: the main cmake file
- `CTestConfig.cmake`: the CTest configuration file



# Dependencies
Unlike in Python and Java, that have pip and maven, C++ does not have a standard package manager. Instead, there are plenty of ways how to install the dependencies and CMake then tries to find them. In the following table, we list the most common ways how to install the dependencies together with theri pros and cons.

| Method | Platform-independent | Automatic install of the dependency tree | Can install build configuration tools | Support easily determined |
| --- | --- | --- | --- | --- |
| CMake `--install` | yes | no | yes | no |
| vcpkg | yes | yes | yes | yes |
| CMake `FetchContent` | yes | no | no | no |
| CMake `ExternalProject` | yes | 



## Vcpkg Libraries

1. type `vcpkg list`, if the library you need is not listed, continue to the next steps
1. type `vcpkg search <library simple name>` and inspect the result to determine the exact name of the package you need
	- if the library is not listed, check the presence in [vcpkg repo](https://repology.org/projects/?inrepo=vcpkg)
	- if the library is in repo, but search does not find it, [update vcpkg](#update)
1. type `vcpkg install <exact name>` to install the package
1. at the end of the installation log, there will be a cmake command needed to integrate the library, put it to the appropriate place to your `CMakeList.txt file`

To display the cmake commands for the installed libraries, just run `vcpkg install <exact name>` again.
    
### Boost
With boost, we should install only the necessary components. Then to include boost, we need:

- `find_package(Boost REQUIRED)`
	- with all compiled components listed
- `target_include_directories(<YOUR TARGET NAME> PUBLIC ${Boost_INCLUDE_DIRS}) `

Sometimes, it may be usefull to find out which boost components require linking. The list in the boost documentation, both for [Unix](https://www.boost.org/doc/libs/1_85_0/more/getting_started/unix-variants.html#header-only-libraries) and [Windows](https://www.boost.org/doc/libs/1_85_0/more/getting_started/windows.html#header-only-libraries).

### JNI
for JNI, a `JAVA_HOME` system property needs to be set to the absolute path to the JDK, e.g., `C:\Program Files\Java\jdk-15.0.1`


## Gurobi

 1. If you don’t have Gurobi installed, do it now, and check that the installation is working
	- Windows: just install as usual  
	- Linux:
		1. download the archive to `/opt`
		2. `sudo tar xvfz <gurobi archive>`
		3. add the the [file that introduce environment variables needed for gurobi](https://drive.google.com/file/d/1Vr5VReq2_rOMNm4bsC7HJ9xELeiKeiTR/view?usp=sharing) to `etc/profile.d`
 2. **Linux only:** it is necessary to build the C++ library for your version of the compiler. Steps:
	1. `cd <GUROBI DIR>/linux64/src/build/`
	2. `make`
	3. `mv libgurobi_c++.a ../../lib/libgurobi_c++_<some id for you, like version>.a`
	4. `cd ../../lib/`
	5. `ln -sf ./libgurobi_c++<some id for you, like version>.a libgurobi_c++.a`
 3. Follow [this guide](https://support.gurobi.com/hc/en-us/articles/360039499751-CMake-C-C-compilation-of-Gurobi-projects), specifically:
	1. put the attached  [our custom FindGUROBI script](https://drive.google.com/file/d/1h9JovBfjxnnQKLjBPIjSfQQpmEhn3VKC/view?usp=sharing) to:
			- Windows: `C:\Program Files\CMake\share\cmake-<your cmake
version>\Modules/`
			- Linux: `/opt/<CMAKNAME>/share/cmake-<VERSION>/Modules`
	2. to your `CMakeLists.txt`, add:
			- `find_package(GUROBI REQUIRED)`
			- `target_include_directories(<your executable> PRIVATE ${GUROBI_INCLUDE_DIRS})`
			- `target_link_libraries(<your executable> PRIVATE ${GUROBI_LIBRARY})`
			- `target_link_libraries(<your executable> PRIVATE optimized ${GUROBI_CXX_LIBRARY} debug ${GUROBI_CXX_DEBUG_LIBRARY})`
	3. try to load the cmake projects (i.e., generate the build scripts using cmake).
	4. if the C++ library is not found (`Gurobi c++ library not found`), check whether the correct C++ library is in the gurobi home, the file `<library name>.lib` has to be in the `lib` directory of the gurobi installation. If the file is not there, it is possible that your gurobi version is too old

### Update Gurobi

- Updating is done by [installing the new version](https://www.gurobi.com/downloads/gurobi-software/) and generating and using [new licence key](https://www.gurobi.com/downloads/end-user-license-agreement-academic/).
- after update, you need to delete your build dir in order to prevent using of cached path to old Gurobi install
- Also, you need to update the library name on line 10 of the `FindGUROBI.cmake` script.




## Other Libraries Not Available in vcpkg
### Test Library linking/inclusion
For testing purposes, we can follow this simple pattern:

1. build the library
2. include the library: `target_include_directories(<target name> PUBLIC <path to include dir>)`, where include dir is the directory with the main header file of the library.
3. if the library is not the header only library, we need to:
	3.1  link the library: `target_link_libraries(<target name> PUBLIC <path to lib file>)`, where path to lib file is the path to the dynamic library file used for linking (`.so` on Linux, `.lib` on Windows).
	3.2. add the dynamic library to some path visible for the executable
		- here the library file is `.so` on Linux and `.dll` on Windows
		- there are plenty options for the visible path, the most common being the system `PATH` variable, or the directory with the executable. 


## Dependencies with WSL and CLion
In WSL, when combined with CLion, some find scripts does not work, because they depend on system variables, that are not correctly passed from CLion SSH connection to CMake. Therefore, it is necessary to add hints with absolute path to these scripts. Some of them can be downloaded [here](https://drive.google.com/drive/folders/1rWVl_T3p0cIf6QBYFtc-sEfuA-TUs2CU?usp=sharing). Package that require these hints:

-   JNI
-   Gurobi
    


# Refactoring

The refactoring of C++ code is a complex process, so the number of supported refactoring operations is limited. In Visual Studio, the only supported refactoring operation is renaming. In IntelliJ tools (CLion, ReSharper C++), there are more tools available, but still, the refactoring is not as powerful nor reliable as in Java or Python.

Other alternative is to implement the refactoring manually, with a help of some compiler tools like [clang Refactoring Engine](https://clang.llvm.org/docs/RefactoringEngine.html) ([example project](https://github.com/realincubus/clang-refactor)). 


## Changing Method Signature

As of 2023-10, there is no reliable way how to change the method signature in C++. The most efficient tool is the method signature refactorin in either CLion or ReSharper C++. However, it does not work in all cases, so it is necessary to check and fix the code manually.



# Standard Library
The strucure and organization of the [standard library](https://en.wikipedia.org/wiki/C%2B%2B_Standard_Library) is different on Windows and Linux.

On **Windows** (specificly when using MSVC) the library is called MSVC C Runtime (CRT). It is divided between:

- `VCRuntime<version>.dll`: contains the parts that interacts with the OS
	- new versions are released with new versions of Visual Studio
- `ucrtbase.dll`: contains other parts of the CRT
	- non-versioned, the same for all versions of Visual Studio
- many other libraries

On **Linux**, the library is divided between C and C++ standard libraries:

- C++ Standard Library: contains the standard C++ features described in the C++ standard.
	- GCC: [GNU C++ Library (`libstdc++`)](https://gcc.gnu.org/onlinedocs/libstdc++/)
		- the backward compatibility is maintained by the exported symbols marked as `GLIBCXX_<version>`. The max GLIBCXX version per GCC version is listed in the [ABI page](https://gcc.gnu.org/onlinedocs/libstdc++/manual/abi.html)
	- LLVM: `libc++`
- [C Standard Library (`glibc`)](https://en.wikipedia.org/wiki/Glibc): contains the standard C features described in the C standard.
	- To get the version, run `ldd --version`

## Linking to the Standard Library
On both platforms:

- the standard library is linked automatically
- the standard library is linked dynamically by default

However, Windows and Linux have different attitudes towards static linking of the standard library:

- **Windows**: static linking is pretty common and easy to setup:
	- pros: easy way to distribute the application to older systems, possibly decades old
	- cons: even begginers have to check that the executable and all its dependencies link to the same (static vs dynamic) version of the CRT
- **Linux**: static linking is not common and not recommended:
	- pros: the mismatch of the standard library linking between the executable and the dependencies is not a problem
	- cons: the executable is typically not portable to other systems, unless the same version of the standard library is installed (`glibc` is usually stable, but `libstdc++` and `libc++` are not)


### Setting up the correct CRT with MSVC
[official documentation](https://learn.microsoft.com/en-us/cpp/build/reference/md-mt-ld-use-run-time-library)

It is critical to set the runtime library for the executable we are building so that it matches the runtime library used by the dependencies. If the mismatch occurs, it is manifested depending on the situation:

- when we link to a dynamic CRT, but dependencies link to a static CRT, the linker will throw an error, typically for each such dependency
	```plaintext
	LNK2038 mismatch detected for 'RuntimeLibrary': value 'MDd_DynamicDebug' doesn't match value 'MTd_StaticDebug' in ..
	```
- when we link to a staticCRT, but dependencies link to a dynamic CRT, the linker proceeds without errors, but the program crashes at runtime. Typically, some allocation/deallocation error occurs.

The CRT is set by compiler flags (see the table below). 

- These flags are typically passed to the compiler by the build system based on the build configuration files (e.g., `MSBuild` files).
- They affect all parts of the CRT

If we generate thes files by the IDE (Visual Studio), we have to set the CRT in the IDE. If they are generated by **CMake**, there are three possible situations:

- we use the dynamic CRT (default): nothing has to be done
- the build is handled by vcpkg (libraries installed with `vcpgk install`): the runtime library is set by the [`VCPKG_CRT_LINKAGE`](https://learn.microsoft.com/en-us/vcpkg/users/triplets#vcpkg_crt_linkage) variable in the triplet file. Nothing has to be done.
- we use the static CRT: we have to set the `CMAKE_MSVC_RUNTIME_LIBRARY` variable in the `CMakeLists.txt` file. if we use vcpgk libraries, we should set it based on the triplet used:
	```cmake
	if (VCPKG_TARGET_TRIPLET MATCHES "-static")
		set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
	endif()
	```

To **determine if the type of the runtime library used by the target**, we can explore the build script for the target, For MSBuild, the runtime library is set by the `RuntimeLibrary` property. To **determine the runtime library used by a library**, we can use the [dumpbin](https://docs.microsoft.com/en-us/cpp/build/reference/dumpbin-reference) tool.
This tool is part of the Visual Studio installation and can be run from the Developer Command Prompt or Developer PowerShell. The following command will display the runtime library used by the library:
```bash
dumpbin /directives <path to the library>
```

The following **compiler flags** are available:

| Option | Copiler flag | MSBuild name | Description | Linged library |
|--------|--------------|--------------|-------------|----------------|
| Multi-threaded Dynamic | `/MD` | `MultiThreadedDLL` | The default option. The application uses the dynamic version of the runtime library.  | `msvcrt.lib` |
| Multi-threaded Dynamic Debug | `/MDd` |  `MultiThreadedDebugDLL` | The debug version of the dynamic runtime library. | `msvcrtd.lib` |
| Multi-threaded Static | `/MT` | `MultiThreaded` | The application uses the static version of the runtime library. | `libcmt.lib` |
| Multi-threaded Static Debug | `/MTd` | `MultiThreadedDebug` | The debug version of the static runtime library. | `libcmtd.lib` |
| DLL | `/LD` | | The application is compiled as a DLL. | - |
| DLL Debug | `/LDd` | | The debug version of the DLL. | - |

By default, the `/MD`/`/MDd` flags are used depending on the build type.


## Resouces

- [MSVC CRT on Wikipedia](https://en.wikipedia.org/wiki/Microsoft_Windows_library_files#CRT)
- [CRT reorganization blogpost from 2015](https://devblogs.microsoft.com/cppblog/introducing-the-universal-crt/)
- [GitHub repo with the relesed CRT sources, useful information, and links](https://github.com/huangqinjin/ucrt)



# Exporting symbols for shared libraries

When creating a shared library, we have to specify which symbols are exported. These are the only symbols that can be directly used from the client code. This is done using special keywords. Because the keywords are different for different compilers, usually, some macros are used instead. Typically, these macros:

- use the correct keyword for the compiler
- support disabling the keyword for building static libraries or executables

The macros are typically defined in a dedicated header file called *export header*. This file is then included in every header file that defines a symbol that should be exported. 

For the whole export machinery to work, we need to:

- create the export header file and include it in every header file that defines an exported symbol
- mark the symbols that should be exported with the export macro
- use CMake to supply the correct compiler flags used in the export header

## Creating the Export Header
We can generate the export header file using the [`GenerateExportHeader`](https://cmake.org/cmake/help/latest/module/GenerateExportHeader.html) module. We can get it by the following code:

```cmake
add_library(<target name> SHARED <files>)
generate_export_header(<target name>)
```

This will generate the export header file in the build directory. However, the export file is different for different compilers. Therefore, it is best to copy the file for each compiler and then merge the macros to create a universal export header file. Alternatively, we can use some proven export header file.

Finally, we can store the export header file in the source directory and include it in every header file that defines an exported symbol.


## Marking the Symbols
Usually, we mark the following symbols for export:

- classes: `class <export macro> MyClass{...}`
- functions: `<export macro> <return type> my_function(...)`

Other symbols does not have to be exported as they are automatically exported by the compiler:

- enums and enum classes
- constants
- templates

Additionaly, only the symbols needed by external code should be exported. The exeption is when the the interface use templates. In this case, all symbols used by the template (but not the template itself) should be exported.

The `<export macro>` from the `GenerateExportHeader` is named `<target name>_EXPORT`, we can check the exact name in the export header file.




## CMake Configuration

Now the shared library build should work correctly. However, the static library build will be full of warnings, because the export macro is not intended for static libraries. The same is true for executables. Therefore, we need to set a special property for each target that uses the export header and is not a shared library:
```cmake
target_compile_definitions(<static/executable target name> PUBLIC <static condition macro >)
```
The static condition macro from the `GenerateExportHeader` is named `<target name>_STATIC_DEFINE`. If not clear, we can find the exact macros' names in the export header file.


## Resouces

- [tutorial on decovar](https://decovar.dev/blog/2021/03/08/cmake-cpp-library/)



# Compilation for a specific CPU

## MSVC
 MSVC cannot compile for a specific CPU or CPU series. It can, however, use new instructions sets more efficiently if it compiles the code without the support for CPUs thad does not support these instruction sets.

The command for the compiler is: `/arch:<set name> (see [MSVC documentation](https://learn.microsoft.com/en-us/cpp/build/reference/arch-x64?view=msvc-170) for details).


 ## GCC
 In GCC, the [`march`](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html) option enables compilation for a specific hardware.
ml) option enables compilation for a specific hardware.

pects that you use vcpkg in a per-project configuration. To make it work, add: `-DCMAKE_TOOLCHAIN_FILE=<vcpkg location>/scripts/buildsystems/vcpkg.cmake`
	- To change build options (`option` in `CMakeLists.txt`), run cmake with `-D <option name>=<option value> <build dir>`. Example: `cmake -D BUILD_TESTING=OFF .`

    
## Building
For building, use:
```bash
cmake --build <build dir>
```
where build dir is the directory containing the build scripts (`CmakeFiles` folder).

To list the build options:
```
cmake -L
```

### Specify the build type (Debug, Release)
To build in release mode, or any other build mode except for the default, we need to specify the parameters for CMake. Unfortunately, these parameters depends on the build system:

- **Single-configuration systems** (Unix, MinGW) 
- **Multi-configuration systems** (Visual Studio)

#### Single-configuration systems
Single configuration systems have the build type hardcoded in the build scripts. Therefore, we need to specify the build type for CMake when we generate the build scripts:
```bash
cmake ../ -DCMAKE_BUILD_TYPE=Release
```
**By default, the build type is `Release`**.

#### Multi-configuration systems
In multi-configuration systems, the `-DCMAKE_BUILD_TYPE` parameter is ignored, because the build configuration is supposed to be determined when building the code (i.e., same build scripts for debug and for release). Therefore, we omit it, and instead specify the `--config` parameter when building the code:
```bash
cmake --build . --config Release
```

### Specify the target
We can use the `--target` parameter for that:
```cmake
cmake --build . --target <TARGET NAME>
```

## Clean the source files
Run:
```
cmake --build . --target clean
```


# Handling Case Insensitivity
Windows builds are, in line with the OS, case insensitive. Moreover, the Visual Studio does some magic with names internally, so the build is case insensitive even on VS WSL builds.

The case insensitivity can bring inconsistencies that later breake Unix builds. Therefore, it is desirable to have the build case sensitive even on Windows. Fortunatelly, we can toggle the case sensitivity at the OS level using this PowerShell command:

```PowerShell
Get-ChildItem <PROJECT ROOT PATH> -Recurse -Directory | ForEach-Object { fsutil.exe file setCaseSensitiveInfo $_.FullName enable }
```

Note that this can break the git commits, so it is necessary to also configure git in your case-sensitive repo:
```
git config core.ignorecase false
```



