# Command Line Interface (CLI)
This chapter follows the [POSIX standard](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html), with the [GNU long option extensions](https://www.gnu.org/software/libc/manual/html_node/Argument-Syntax.html).

There are two main types of CLI arguments:

- **Options**: (e.g., `--help`, `-h`) are used to change the behavior of the program. They are usually optional and can be in any order.
- **Operands**: (e.g., `file.txt`) are the input data for the program. They are usually required and their order is important.

All operands should be placed after all options. 


## Options
Options can be of two types:

- **Short options**: (e.g., `-h`) are one character long and are prefixed with a single dash.
- **Long options**: (e.g., `--help`) are multi-characcter and are prefixed with two dashes.

Options can have arguments:

- **Short options** and their arguments are separated by a space or can be concatenated, e.g., `-o file.txt` or `-ofile.txt`. The first variant is strongly recommended.
- **Long options** and their arguments are separated by a space or can be concatenated with an equal sign, e.g., `--output file.txt` or `--output=file.txt`. 

Also, short options can be grouped, e.g., `-h -v -o file.txt` can be written as `-hvo file.txt`.


## Multiple values in one option or operand
If an option or operand contains multiple values (e.g., a list of files), the values should be separated by a comma, e.g., `--files file1.txt,file2.txt,file3.txt`.


# Escape Sequences
[Wikipedia](https://en.wikipedia.org/wiki/Escape_sequences_in_C)

Escape sequences are sequences of characters in text with some prefix that have a special meaning. There are multiple reasons why to introduce escape sequences:

- **clashing characters escape sequences**: to use characters that have a special meaning in the context, e.g.:
    - `\{` in regular expressions to match a literal `{` character
    - `{{` in Python string literals to match a literal `{` character
    - `\"` in YAML string literals wrapped in double quotes to match a literal `"` character
- **whitespace escape sequences**: to use visible and non-disruptive whitespace characters, e.g.:
    - `\t` to insert a tab character in C-like languages
    - `` `t `` in insert a tab character in PowerShell
- **control escape sequences**: to encode non-textual instructions in text (a form of [in-band signaling](https://en.wikipedia.org/wiki/In-band_signaling)), e.g.:
    - `\a` to send an alert sound in C-like languages
    - `\x1b M` to move the cursor up in terminal (ANSI escape sequence)

Escape sequences are composed of a *prefix*, typically shared by all escape sequences of the same type, and the character (or sequence of characters) that have a special meaning. Note that even non-printable characters can be used, which is mostly used for control escape sequences.

The name "escape sequence" was probably coined by the massive use of ANSI escape sequences (prefixed with the escape character `\x1b`) in the before-GUI era.


## Terminal Control Escape Sequences
Terminal control escape sequences are *control escape sequences* that are used to control the terminal or terminal emulator. Without them, programs would need a separate program interface to control the terminal to do anything besides printing text. As there are many different terminals and programs, running different operating systems, such interface program interface would be impossible to create. Instead, control escape sequences established as a standard for terminal control.

The standard for terminal control escape sequences are the [ANSI escape sequences](https://en.wikipedia.org/wiki/ANSI_escape_code). In the reminder of this section, we will refer to  this standard.

There are several **groups of ANSI escape sequences**:

- [**Single characters (C0 control codes)**](https://en.wikipedia.org/wiki/C0_and_C1_control_codes#C0_controls): technically, these are not escape sequences, as they have no prefix. But we list them here as they are used to control the terminal, and they are part of the same control sequence standards. Examples:
    - `0x07`, `\a`: Bell (alert sound)
    - `0x0D`, `\r`: Carriage Return
    - `0x1B`: Escape
- [**Field Separator (FS) Escape Sequences**](https://en.wikipedia.org/wiki/ANSI_escape_code#Fe_Escape_sequences): in the format of `ESC<character>`, where the `<character>`, referred to as [C1 control code](https://en.wikipedia.org/wiki/C0_and_C1_control_codes#C1_controls), is between `0x80` and `0x9F`. Examples (prefixed with ESC):
    - `M`, `0x8D`: Move up one line
    - `[`, `0x9B`: Control Sequence Introducer
    - `]`, `0x9D`: Operating System Command
- [**Control Sequence Introducer (CSI) Escape Sequences**](https://en.wikipedia.org/wiki/ANSI_escape_code#Control_Sequence_Introducer_commands): in the format of `ESC[<character sequence>]`, where the `<character sequence>` is a sequence of characters. Examples (prefixed with `ESC[`):
    - `<n>A`: Move cursor up by `<n>` lines
    - `<n>;<m>H`: Move cursor to line `<n>` and column `<m>`
    - `<n>T`: Scroll down by `<n>` lines
    - `<styling>m`: Set text styling using the [Set Graphics Rendition (SGR) codes](https://en.wikipedia.org/wiki/ANSI_escape_code#SGR)
- [**Operating System Command (OSC) Escape Sequences**](https://wezterm.org/escape-sequences.html#operating-system-command-sequences): in the format of `ESC]<character sequence>`, where the `<character sequence>` is a sequence of characters. Examples (prefixed with `ESC]`):
    - `0;<title>ST`: Set terminal title to `<title>`
    - `9;<notification>ST`: Send OS notification with `<notification>`


We have multiple ways how to **represent ANSI escape sequences**:

| Representation Name | Example: Bell | Usage |
| - | - | - |
| Name | Bell | Used in manuals and documentation |
| Abbreviation | BEL | Convential abbreviation, typically used in text editors when non-printable characters are displayed |
| [Hexadecimal notation](https://en.wikipedia.org/wiki/Hexadecimal) | `\x07` | real data representation, input for terminals |
| [C escape sequence](https://en.wikipedia.org/wiki/C_escape_sequence) | `\a` | Literals in C-like languages |
| [Caret notation](https://en.wikipedia.org/wiki/Caret_notation) | `^G` | Typical terminal output representation of non-printable characters. Also, some programs, e.g., screen, accept this notation as input. |


When **typing ANSI escape sequences into the terminal** (e.g., with `echo`), we need to be careful, as there are many pitfalls:

- It may be tempting to use the "corresponding" key on the keyboard, but that typically does not work. For example, the Escape key does not emit the ASCII [Escape character](https://en.wikipedia.org/wiki/Escape_character#ASCII_escape_character).
- Most terminals support C escape sequences, but these are defined only for a limited set of characters.
- Hexadecimal notation usually works, but the input syntax differs between terminals.


### Support
Unix terminals typically support ANSI escape sequences. In Windows console host, the support started in Windows 10, version 1511 (2016). But even this upgraded console host, or the Windows Terminal, do not support all ANSI escape sequences.




# Exceptions
Exceptions should be used to handle erroneus situations that are expected to happen. Exceptions should **not** be used for:

- **Flow control**, e.g., parse float from input, catch exception and try integer, then catch exception and try string... 
- **Unexpected situations**, e.g., a method should always return a positive number, but it returns a negative one. For this we should use assertions, not exceptions.

There are many types of exceptions, encapsulating different types of error description data. However, to begin with, it is not important to use some specific exception type. Using some general exception class is always much better than not using exceptions at all.


# Tests
There are many types of software tests:

- **Unit tests**: The most common and known ype of tests. They test individual units of code, e.g., functions, classes, or modules.
- **Integration tests**: test how different units of code work together.
    - still a white-box test: we test internction of multiple components, but not the whole software.
- [**Functional tests**](https://en.wikipedia.org/wiki/Functional_testing): test the functionality of the software from the user's perspective.
    - typically a black-box test: we run an executable and check the outputs.
    - [**Smoke tests**](https://en.wikipedia.org/wiki/Smoke_testing_(software)): Test the minimum functionality of the software.
        - sometimes, it just builds the software. In this case, it may be called a *build verification test*.
        - sometimes, it runs the software with a minimal set of inputs. This way, we can check if the runtime libraries are correctly linked and if the software can be executed.
    - [**Regression tests**](https://en.wikipedia.org/wiki/Regression_testing): test if the new version of the software behaves the same as the previous one. This can mean testing the equivalence of:
        - the output of the software,
        - the performance of the software,
        - the compilation time or the size of the binary,..

Test cases for each test type can be written using two main approaches:

- [**Black-box testing**](https://en.wikipedia.org/wiki/Black-box_testing): the test cases are written without knowing the internal structure of the software. It does not require any knowledge of the implementation details. However, it can be less effective in finding bugs: multiple test cases can test the same functionality, and some functionalities can be left untested.
- [**White-box testing**](https://en.wikipedia.org/wiki/White-box_testing): the test cases are written with the knowledge of the internal structure of the software. It can be more effective in finding bugs, but it requires a deep understanding of the software. It can also lead to a situation where the tests are too tightly coupled with the implementation, and the tests need to be rewritten when the implementation changes.

Common terms in testing:

- **Test case**: a single test that checks a single aspect of the code.
- **Test suite**: a collection of test cases.
- **Test runner**: a tool that runs the test suite and reports the results.
- **Test fixture**: a set of initial conditions for a test case. Typically, it is a function that is run before *each* test case and that sets up the environment for the test case.

## Testing private methods
An urgent need to test privete method accompanied with a lack of knowledge of how to do it is a common problem. In almost all programming languages, the testing of private methods is obsturcted by the language itself, i.e., the test frameworks does not have a special access to private methods. In this section we disscuss the usuall solutions to this problem. These implementation is specific  to a particular language, but the general ideas are the same.

The possible approaches are:

- **Do not directly test the private method**: Sometimes, the private method can be tested indirectly using a public method with minimal effort. This way, we test both the private method, and its interaction with the public method.
- **Makeing the method public**: Only recommended if the method should be exposed, i.e., its functionality is not limited to the class itself.
- **Move the method to a different class**: Maybe, the method is correcly marked as private in the current context, but it can also be extracted to its own class, where it will become the main method of the class. This applies to methods that can be used in other contexts, or for methods contained in large classes.
- **Mark the method as internal and make it public**: This is a strategy that can be always applied with minimum effort. Various ways how to signalize that the method is intended for internal use are:
    - **Naming convention**: The method name can start with an underscore, e.g., `_my_method`.
    - **Documentation**: The comments can contain a warning that the method is intended for internal use.
    - **Namespace**: The method can be placed in a namespace that signals that it is intended for internal use, e.g., `internal::my_method`.
- **Special access**: We can use special language-dependant tools that can provide a special access to private methods:
    - in C++ the `friend` keyword can be used to grant access to a class to another class. 
    - In Java, the `@VisibleForTesting` annotation can be used to mark a method as visible for testing. 
    - In Python, the `__test__` attribute can be used to mark a method as visible for testing.


# Profiling
[wikipedia](https://en.wikipedia.org/wiki/Profiling_(computer_programming))

Profiling is a process of measuring the performance of the code and finding bottlenecks. Typically, we profile CPU, memory, GPU, or I/O operations. Profiling may be achieved in two ways:

- **Built-in capabilities of the programming language**: Callback are build into the running environment (virtual machine), e.g., in Python
- [**Instrumentation**](https://en.wikipedia.org/wiki/Instrumentation_(computer_programming)): The code is modified to include profiling code, e.g., in C++

The profilers may differ in the measuring precission. Two main approaches are:

- **Deterministic (event-based)**: The profiler measures the time spent in each function call.
- **Statistical (sample-based)**: The profiler measures the time spent in each function call by sampling the execution trace.

Finally, compilers may also be classified by the level of granularity:

- **Function-level**: The profiler measures the time spent in each function call.
- **Line-level**: The profiler measures the time spent in each line of code.

The level of granularity is important for the profiler results. The more granular the profiler is, the more detailed the results are. However, the more granular the profiler is, the more data is collected and the more time is needed to process the results.


## Profiler Results
There are various ways how to display the profiler results. The most common are:

- [**Flame Graph**](https://tech.popdata.org/Flame-Graphs-Performance-Tuning-Made-Easy/): A quite modern visualization. On y-axis, it displays each function call positioning it according to the call stack. On x-axis, it displays the time spent in each function call. Typically, the main function is displayed at the bottom (y = 0) and spans the entire x-axis. 
    - The hotspots are calls that are both wide and have a high y-value, more precisely, blocks with high absolute difference between their width and the sum of the widths of the blocks on top of them.
    - example:
    ![Flame Graph example](https://tech.popdata.org/images/cps1970_before_fix_dwarf_gcc53.svg)
- **Call Tree**: An hierarchic tree-like view where the root is typically the main function, and nodes on the same level should be called from the same function, their parent node.
    - in GUI applications, the individual nodes are typically expandable
- **Function List**: A flat list of functions, typical columns are execution time and own execution time.
- [**Call Graph**](https://en.wikipedia.org/wiki/Call_graph): A graph where the nodes are the functions and the edges are the function calls. 
    example:
    ![Call Graph example](https://upload.wikimedia.org/wikipedia/commons/2/2f/A_Call_Graph_generated_by_pycallgraph.png)

- [**Call Stack**](https://en.wikipedia.org/wiki/Call_stack): A stack of the function calls. The top is the main function. The bottom is the function calls. The time spent in each function call is the time spent in each function call.



# Finding Duplicates
For finding duplicates, there are two possible approaches:

- **Using hash sets**: iteratively checking if the current element is in the set of already seen elements and adding it to the set if not. 
- **Sorting**: sorting the collection and then for each element checking if the current element is the same as the previous one. 

Comparison:

| Approach | Time complexity (worst case asymptothic)| Time complexity (average expected) | Space complexity | allocation complexity |
| --- | --- | --- | --- | --- |
| Sets | *O(log n)* (both contains and add) | *O(1)* (both contains and add) | *O(n)* | *O(1)* |
| Sorting | *O(n log n)* (sorting) | *O(n log n)* (sorting) + *O(n)* (duplicates check) | *0* or *O(n)* if we need to left the source collection unsorted | *0* or *O(1)* in case of new collection |



# Releasing the software
When releasing the software, you should follow the steps for each particular language and distribution channel. However, there are some common steps that should be done for each release which are described in this section, namely:

- **Versioning**: update the version number in the distribution files (e.g., `setup.py`, `pom.xml`, `package.json`, etc.).
- **Changelog**: update the changelog file with the new version and the changes.
- **License**: check if the license is present in all files and if it is up-to-date.

## Licenses
Licensing has two parts:

- add the `LICENSE` file to the root of the project if not already present and
- add the license to the top of each source file.

The first part is easy, just copy the license text to an empty file named `LICENSE` at the root of the project. To choose a license for your project, you can use the [Choose a License](https://choosealicense.com/) website.

The second part can be automated using the [licenseheaders fork](https://github.com/F-I-D-O/licenseheaders) of the original [licenseheaders](https://github.com/johann-petrak/licenseheaders) project. A typical usage is:
```bash
licenseheaders -t mit -o "Czech Technical University in Prague" -cy -n ShoDi -u "https://github.com/aicenter/ShoDi" -d C:\Workspaces\AIC\shortest-distances\
```
where:

- `-t mit` specifies the template to use (MIT license in this case),
- `-o "Czech Technical University in Prague"` specifies the organization name,
- `-cy` specifies to replace the years in the existing headers with the current year,
- `-n ShoDi` specifies the project name,
- `-u "https://github.com/aicenter/ShoDi"` specifies the project URL,
- `-d C:\Workspaces\AIC\shortest-distances\` specifies the directory to process.



# Keymap

- **Copy**: `Ctrl` + `C`
- **Cut**: `Ctrl` + `X`
- **Paste**: `Ctrl` + `V`
- **Toggle comment**: `Ctrl` + `Q`
- **Search in file**: `Ctrl` + `S`
- **Sellect all**: `Ctrl` + `A`
- **Format selection**: `Ctrl` + `F`
- **Format File**: `Ctrl` + `Shift` + `F`
- **Build**: `Ctrl` + `B`

## Refactoring

- **Rename**: `Ctrl` + `R` 
- **Change signature**: `Ctrl` + `G`
- **Text transform**: `Ctrl` + `T`
    - ` + U`: to upper case
    - ` + T`: toggle case
- **Surround with**: `Ctrl` + `W`



# EditorConfig
[homepage](https://editorconfig.org/)

EditorConfig is a standard for defining coding styles and configurations for IDEs.

Common settings are:

- `end_of_line`: the end of line character, e.g., `lf`, `cr`, `crlf`



# MSBuild

- [Wikipedia](https://en.wikipedia.org/wiki/MSBuild)
- [GitHub](https://github.com/dotnet/msbuild)
- [Official documentation](https://learn.microsoft.com/en-us/visualstudio/msbuild/)

The MSBuild is a XML-based build sequencing tool. It is used for building C++, C#, and Visual Basic Applications.

The main files MSBUild use to build a project are called *project files*:

- `.vcxproj`: for C++ projects
- `.csproj`: for C# projects

Besides, there can be also solution files (`.sln`, or more recent `slnx` format) that group multiple projects.

All properties are stored in the root element of the project file: `


## Project File
[Official documentation](https://learn.microsoft.com/en-us/aspnet/web-forms/overview/deployment/web-deployment-in-the-enterprise/understanding-the-project-file)

The MSBuild project file is a XML file. The file is structure is presented in the following picture:

![Project File](./image2.png)
source: https://learn.microsoft.com/en-us/aspnet/web-forms/overview/deployment/web-deployment-in-the-enterprise/understanding-the-project-file

Under the root `Project` element, the project definition is divided into three types of elements:

- [`PropertyGroup`](https://learn.microsoft.com/en-us/aspnet/web-forms/overview/deployment/web-deployment-in-the-enterprise/understanding-the-project-file#properties-and-conditions): contains the properties for the project, like .NET version
- [`ItemGroup`](https://learn.microsoft.com/en-us/aspnet/web-forms/overview/deployment/web-deployment-in-the-enterprise/understanding-the-project-file#items-and-item-groups): contains the items for the project, like source files, dependencies, etc.
- [`Target`](https://learn.microsoft.com/en-us/aspnet/web-forms/overview/deployment/web-deployment-in-the-enterprise/understanding-the-project-file#targets-and-tasks): build target specification
- `ItemDefinitionGroup Condition="<configuration>"`: contains the properties for the given configuration.

Other targets can be referenced using `<ProjectReference>` elements inside `<ItemGroup>`. Theses targets are built before the current target.



# JetBrains Products

## Configuration

### Compact tabs

- **Settings** -> **Appearance & Behavior** -> **New UI** and select `Compact mode`


### Layouts
Layout is not synced between products and computers by default. To store and sync the layout:

1. Arrange the IDE as you want
1. `Window` -> `Layouts` -> `Save current layout as new...` 
1. On other computers, `Window` -> `Layouts` -> `<Layout Name>` -> `Restore`


### Advanced Configuration - Registry
Sometimes, we need to edit advenced settings like with id `cidr.debugger.gdb.usePythonToLoadData`. This registry can be accessed by `Help` -> `Find Action...` -> type `Registry` -> find the desired setting.


## Troubleshooting


### Update is paused and does not resume even after closing the IDE
Probably, the IDE installation directory is blocked by some other process. Try to close the WSL. If it does not help, find out which process is blocking the directory (On Windows: `C:\Users\<User>\AppData\Local\Programs\<IDE name>`)


### Output console inserts new line when \r is used
This is unfortunately a default behavior of the IDE output console. To mitigate this, we have to emulate the console. To do this, open the run configuration and check the `Emulate terminal in output console` option.


# Visual Studio Code

## Configuration
In VS Code, the configuration is stored in the `settings.json`.

There is a

- **system file**, stored in `<VS Code installation directory>/resources/app/settings.json`, and
- **workspace file**, with a higher priority, stored in the `<workspace>/.vscode/settings.json`.

Typically, the settings are configured using UI, which can be accessed by clicking on the gear icon in the bottom left corner of the window and selecting `Settings`. 

Some settings can only be configured by editing the `settings.json` file. If it is the case, there is typically a button in the UI that opens the file in the editor.

There is a lot of options, and the UI is very basic. Therefore, it is usually best to use the search box to find the setting you are looking for.

### Basic Configuration

- Enable Multi-row tabs: `workbench.editor.wrapTabs`

#### Forward and backward navigation
To display forward and backward navigation:

1. Right click on the top toolbar
1. Select `Command Center`

#### Set a visual guidline at 120 characters
To set a visual guidline at 120 characters, we can use the `editor.rulers` setting:

1. open the settings and search for `rulers`.
1. click on `Edit in settings.json`
1. add the following:
    ```json
    "editor.rulers": [
        120
    ]
    ```

### Language specific settings
Almost all settings can be set specifically to some language.  To do that:

1. in settings, next to the filter box, click on the filter icon and select language
2. select the language
3. find the setting either manually or by adding more filters
4. change the setting

To be sure that the setting is applied only to the selected language, look at the panel under the search box. Instead of `User`, `Workspace`, there should be `User[<language>]`, `Workspace[<language>]`.

Language specific settings can be also configured in the `settings.json` file. Just modify the language section (object) of the `settings.json` file. Example:
```json
"editor.formatOnSave": false,
"editor.defaultFormatter": "esbenp.prettier-vscode",
"[python]": {
    "editor.formatOnSave": true
}
```
Here we configure the editor to format the code on save only for Python.


### Code Style
Code stylke can be only configured in the `settings.json` file, there is no GUI for it. Typically, we apply the settings to only one language by adding them to the language section of the `settings.json` file. The typical settings are:

- `editor.insertSpaces`: if true, the editor will insert spaces instead of tabs


### Layout
Compared to a typical IDE, Visual Studio Code offers only a limited layout options. There are four layout areas that can be toggled on or off:

- **Editor area**: in the center, by default
- **Primary sidebar**: on the left, by default
- **Secondary sidebar**: on the right, by default
- **Panel**: at the bottom, by default

#### Editor area
By default, there is a single editor area. Individual files are opened in separate tabs. The area can be divided into multiple columns by two ways:

- showing a preview (if available for the file type): split icon with a looking glass
- split horizontally: edit multiple files side by side: split icon

Specific configurations for the editor area:

- **Show whitespace characters**: `View` > `Apppearance` > `Render Whitespace`.
    - Line endings cannot be shown in the editor, but the status bar shows the line ending of the current file, and by clicking on it, you can change it.

#### Primary sidebar
The primary sidebar has *containers* that behaves like tabs for the primary sidebar. Instead container names, icons are displayed. The important aspect is that **there is no way to create a custom container**. New containers can only by added by installing a specific extension that provides a new container. The containers present in a vanilla VS Code are:

- **Explorer**: contains files, outlines, and Timeline collapsable areas
- **Search**
- **Git**
- **Run and Debug**
- **Extensions**

Extensions that provide new containers are:

- [Latex Workshop](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop)


#### Secondary sidebar


#### Panel
Panel is the only area which we can position at all four sides (top, bottom, left, right). **There can be only one panel**. The panel is divided into tabs.


### Keyboard Shortcuts
Keyboard shortcuts can be customized in GUI, or in the `keybindings.json` file. 

To open the `keybindings.json` file, open the GUI and click on the icon at the top right corner of the window with a tooltip `Open Keyboard Shortcuts (JSON)`.

Most of the operations are available in the GUI, but adding new entries is only possible in the `keybindings.json` file.


## Running and Debugging
Unlike in JetBrains products, running and debugging is the same operation in VS Code. To run a specific configuration, go to the `Run and Debug` container in the primary sidebar and select the desired configuration.

To **add a new configuration**, edit the `launch.json` file. The file is located in the `.vscode` folder. You can also open it from the `Run and Debug` container by clicking `create a launch.json file`.

Note that the Run and Debug container is mostly for executing the code you develop, typically, using the debugger. If you need to execute external tools, without debugging, see the [Tasks](#tasks) section.


### `launch.json` file
[official documentation](https://code.visualstudio.com/docs/debugtest/debugging-configuration)

The `launch.json` file is a JSON file that contains the launch configurations for the project. It is located in the `.vscode` folder.

Typically, the root JSON object  contains only two properties: `version` and `configurations`. The `configurations` property is an array of configuration objects. The following properties are required:

- `name`: the name of the configuration displayed in the drop-down menu in the `Run and Debug` container
- `type`: the type of the configuration, it can be:
    - `debugpy`: for Python
    - `cppvsdbg`: for C++ using the Visual Studio Debugger
- `request`: the request type for the debugger. Either `launch` or `attach`.
- `program`: the path to the program to debug.


## Code Formatting
Formatting in VS Code is defined only for some languages. For others, it has to be installed as an extension. Note that **if the formatting is not defined for a language, selection formatting do nothing**. To check the availability, try to format the whole document, then, an error box should appear.


## Grammar Checking
Unfortunately, intelligent grammar checking using Grammarly is no longer supported in VS Code. Simple check can be achieved using the [LTeX](https://marketplace.visualstudio.com/items?itemName=valentjn.ltex-ls) or [LTeX+](https://github.com/ltex-plus/ltex-ls-plus) extensions.

Installation and configuration:

1. install the extension ([LTeX](https://marketplace.visualstudio.com/items?itemName=valentjn.ltex-ls) or [LTeX+](https://ltex-plus.github.io/ltex-plus/) seems to be more up-to-date)
2. in `settings.json`, add the following:
    ```json
    "ltex.enabled": [
        "text",
        "plaintext",
        <any other language...>
    ]
    ```
3. if it does not work, start the language server manually by pressing `Ctrl` + `Shift` + `P` and selecting `LTeX: Start Language Server`.

To show the server status, press `Ctrl` + `Shift` + `P` and select `LTeX: Show Language Server Status`.


## Tasks
[Documentation](https://code.visualstudio.com/docs/debugtest/tasks)

When coding, running various command line tools (e.g., `pytest`, `npm`, `cargo`, etc.) is often required. To avoid repeating typing the same commands over and over again in console, we can store them as tasks.

Tasks for are stored:

- **Project level**: `.vscode/tasks.json`
- **User level**: `~/AppData/Roaming/Code/User/tasks.json`
    - can be quicky opened with `Command Palette`: `Tasks: Open User Tasks`

### Creating tasks
For some languages, tasks are automatically suggested by the IDE. If the suggestions are accepted, the corresponding tasks are automatically added to the `.vscode/tasks.json` file.

We can also [create tasks manually](https://code.visualstudio.com/docs/debugtest/tasks#_custom-tasks) by adding task objects to the tasks array in the `.vscode/tasks.json` file.


### `tasks.json` file
`tasks.json` file is similar to `launch.json` file: the root JSON object contains a `version` property and a `tasks` property, which is an array of task objects.

The important properties of a task object are:

- `label`: the name of the task displayed in the IDE
- `type`: the type of the task, it can be:
    - `shell`: run a shell command
    - `process`: run a process
- `options`: three properties can be set here:
    - `cwd`: the working directory for the task
    - `env`: the environment variables for the task
    - `shell`: the shell to use for the task
- `command`: the command or process to run
- `args`: the arguments of the command or process (array of strings). Extra quoting is not needed (unlike in Visual Studio).
- `problemMatcher`: the [problem matcher](https://code.visualstudio.com/docs/debugtest/tasks#_defining-a-problem-matcher) to use for the task (array of strings). If not set, the IDE may ask the user to set it when the task is run.


## Command palette
Command palette is a powerful tool that allows us to run any command available in the IDE. We can start it by

- pressing `Ctrl` + `Shift` + `P`
- clicking to the search box and typing `>` 

Each command has a format of `<group>: <command name>`, where group can be extension name or a vscode component name. 


## Troubleshooting
Useful troubleshooting tools are:

- **Developer Tools**: similar to the developer tools in web browsers. Can be opened by:
    - `Help` -> `Toggle Developer Tools`
    - `> Developer: Toggle Developer Tools`
- **Keyboard Shortcuts Troubleshooting**: to check why keyboard shortcuts do not work as expected. To open it: `>Developer: Toggle Keyboard Shortcuts Troubleshooting`
- **Context Inspection**: We can see the context values for current location in the editor. Steps:
    1. `>Developer: Toggle Context Keys`
    2. Click on the desired location in the editor
    3. Check the context object in the developer tools console. 

### Partial suggestions acceptance does not work
This can happen when the accessibility support is enabled. Disable it in `Editor: Accessibility Support` setting (`"editor.accessibilitySupport": "off"` in `settings.json`).


# Cursor
Cursor is a port of Visual Studio Code. Therefore, only things that differ from VS Code are described here.


## Configuration

### Layout
Cursor's layout is even more limited than VS Code's. The secondary sidebar is occupied by the chat interface, and there is no way to change that. Views can be moved in the secondary sidebar, but they appear as another chat window, which dramatically limits the usability.


## Model Types
There are multiple model types available, we can choose them per conversation. We can also change the model mid-conversation, without losing the content of the conversation.

The key fact is that models have different [usage limits](https://cursor.com/help/models-and-usage/usage-limits):

- `auto` and `composer` modes are practically unlimited
- other models have a shared spending limit depending on the subscription plan ($20 for the Pro plan)

The current usage can be checked in the [cursor dashboard](https://cursor.com/dashboard/usage). Disable the `default` and `composer` models in the chart to see the spending on the limited models.


## Rules
Rules can be used to guide the agent's behavior. There are two types of rules:

- **User rules**: Applied to all projects
- **Project rules**: Applied to a specific project
    - note that user rules are not applied in the *workspace* (multi-repo) mode

Project rules can be applied:

- Always
- Agent decides when to apply
- Apply to specific files & folders


## Troubleshooting

### Agent gets stuck
It can happen. The advantage is, that the file changes already done can be reviewed and accepted or rejected. So that should be the first step.

The next step is to click the stop button. Paradoxically, this sometimes unsticks the agent.


# Static Analysis with Semgrep

- [github](https://github.com/semgrep/semgrep)
- [homepage](https://semgrep.dev/)
- [CLI reference](https://semgrep.dev/docs/cli-reference)

Semgrep can be used to analyze many programming languages. It can be invoked manually, as a commit hook, or in CI pipelines.

To install Semgrep, just run `pip install semgrep`. This enables the `semgrep` executable. 

Semgrep has multiple subcommands, most important one is `scan` (default, can be omitted).

There is a [IntelliJ plugin](https://semgrep.dev/docs/extensions/semgrep-intellij) for Semgrep, but it is currently (2026-04-26) not functional on Windows.


## Scanning
Scanning is invoked by `semgrep scan [<options>] <path>` or just `semgrep [<options>] <path>`. If the `<path>` is a directory, the entire directory is scanned. The most important options are:

- `-e <regex>`: the regex to match. Useful for testing
- `--config <config file>`: the config file to use.

## Configuration Files
Semgrep is configured by `YAML` files. The most important root property is `rules`, which is an array of rule objects. Each rule object then define a single rule we want to apply.

The rule object has the following required properties:

- `id`: the id of the rule displayed on the second line of the log message, right below the offending file name. Typical format is like Clang-Tidy's rule names, e.g., `my-rule-name`.
- `message`: the message describing the rule. Displayed under the `id`. User should be able to fix the issue after reading the message.
- `languages`: the languages the rule is applicable to. The valid keys are defined in the [documentation](https://semgrep.dev/docs/writing-rules/rule-syntax#language-extensions-and-languages-key-values).
- `severity`: the severity of the rule. One of the `LOW`, `MEDIUM`, `HIGH`, and `CRITICAL` (all-caps).
- `<pattern rules>`: the pattern rules determine the code to match.

For detailes, see the [documentation](https://semgrep.dev/docs/writing-rules/rule-syntax).

### Pattern Rules
The following pattern rules are supported:

- `pattern`: single pattern to match, e.g., `pattern: do_not_do_this`.
- `patterns`: array of patterns which must all match, e.g.,
    ```yaml
    patterns:
    - pattern: do_not_do_this
    - pattern: when_you_also_do_that
    ```
- `pattern-either`: array of patterns, one of which must match, e.g.,
    ```yaml
    pattern-either:
    - pattern: do_not_do_this
    - pattern: and_also_do_not_do_that
    ```
- `pattern-regex`: match by a regex, e.g., `pattern-regex: ^do_not_do_this$`.

We can use [ellipsis operator](https://semgrep.dev/docs/writing-rules/pattern-syntax#ellipsis-operator) (`...`) to match anything in specific contexts, like, for example, for function calls: `pattern: print(...)`.


## Troubleshooting

### 'charmap' codec can't encode character '\u202a'
This is a current (2026-04-26) bug of Semgrep [[issue](https://github.com/semgrep/semgrep/issues/11280)]. It should be fixed when using Python 3.15. The current workaround is to set python to use UTF-8 encoding by setting the `PYTHONUTF8` environment variable to `1`.

# C4 Diagrams

- [Wikipedia](https://en.wikipedia.org/wiki/C4_model)
- [Homepage](https://c4model.com/)

C4 is a hierarchical diagramming paradigm. It captures high-level of the system, the scope where the UML diagrams are too detailed.

C4 stands for 4 levels of abstraction:

- **System context diagram**: each diagram node represents a software system
- **Container diagram**: each diagram node represents a container, an independently deployable unit of software
- **Component diagram**: each diagram node represents a component, a logical unit of software
- **Code diagram**: a unit of code like a class, or a database table

The concept is independent of any tooling, so multiple tools can be used to create the diagrams.

Additionally, C4 contain these special diagram types:

- [*Deployment diagram*](https://c4model.com/diagrams/deployment): for visualizing the deployment, i.e., where each container will be deployed. These contain:
    - *Deployment nodes*: represent the physical or virtual infrastructure where containers are deployed. 
    - *Container instances*: represent instances of containers deployed within deployment nodes.


## structurizr

- [Homepage](https://structurizr.com/)
- [Documentation](https://docs.structurizr.com/)

Structurizr is a tool for creating C4 diagrams. It consists of a declarative DSL format for defining the diagrams and a tooling: language server, and visualizer.

For each workspace, there are two files:

- `workspace.dsl`: we edit this file to define the model and views
- `workspace.json`: this file is generated by the server, it contains compiled information from the `workspace.dsl` file and some additional information like specific positioning of the elements.

The structurizr can be run:

- as a java program, if you have Java installed, or
- as a Docker container, using the official Structurizr image.


### Java Usage
[Official documentation](https://docs.structurizr.com/binaries#java-war-file)

Run the `structurizr.war` file using the following command:
```bash
java -jar structurizr.war local <structurizr workspace path>
```


### Docker Usage
[Official documentation](https://docs.structurizr.com/binaries#docker-image)

It works as a web server running inside Docker container, and a Browser-based GUI. A dedicated DSL format is used to define the diagrams.

To **install** the Structurizr image, run `docker pull structurizr/structurizr`.

To **run** the Structurizr server, run:
```bash
docker run -it --rm -p 8080:8080 -v <structurizr workspace path>:/usr/local/structurizr structurizr/structurizr local
```


### Structurizr DSL

- [Official documentation](https://docs.structurizr.com/dsl)
- [Format Reference](https://docs.structurizr.com/dsl/language)
- [Tutorial](https://docs.structurizr.com/dsl/tutorial)

Structurizr provides a dedicated format for defining the diagrams. It is a hierarchical format, where nested levels are anclosed in curly braces.

The top level element is the `workspace`, in a format:

```dsl
workspace <name> <description> {<workspace elements>}
```

The workspace elements are:

- `configuration`: the configuration of the workspace.
- `model`: the model of the system. All levels are modelled inside the model element.
- `views`: the views definitions, i.e., the diagrams.


#### Model
Model contains nodes and connections.

##### Nodes

Nodes are defined as:
```dsl
<id> = <type> "<description>" {<children>}
```

The `<children>` are optional. The `<type>` can be:

- `softwaresystem`: level 1
- `container`: level 2
- `component`: level 3
- `code`: level 4
- `person`: level 1

###### Deployment
[Documentation](https://docs.structurizr.com/dsl/cookbook/deployment-view/)

There are also special nodes for *deployment diagrams* (sse the [C4 introduction](#c4-diagrams)):

- `deployment`: level 1
- `deploymentNode`: level 2-n (can be nested)
- `containerInstance`: under a `deploymentNode`


##### Connections
Connections are defined as:
```dsl
<id> = <source> -> <target> "<description>"
```
The id is optional if we do not need to refer to the connection.

Connections can be parallel, i.e., multiple connections can be defined between the same source and target. Note however, that these connections are collapsed if either the source or the target are not directly displayed in the diagram. To override that, add the following rule to the workspace element:
```dsl
!impliedRelationships com.structurizr.model.CreateImpliedRelationshipsUnlessSameRelationshipExistsStrategy
```


##### Views

Each view has a syntax:
```dsl
<level> <main element> <id> {<properties>}
```

Where:

- `<level>`: the level of the diagram (`system`, `container`, `component`, `code`)
- `<main element>`: one of the elements from the model
- `<id>`: identifier. Only alphanumeric characters, `_` and `-` are allowed.

The `<properties>` can be:

- [`include`](https://docs.structurizr.com/dsl/language#include): what to include in the diagram.
- [`exclude`](https://docs.structurizr.com/dsl/language#exclude): what to exclude from the diagram.
- `title`: the title of the diagram.

The inclusion logic is as follows:

- nothing is included by default
- connections between included nodes are included automatically
- excluded elements are not included, overriding inclusion


#### Configuration
Most important configuration options are:

- [`scope`](https://docs.structurizr.com/dsl/language#scope): the [scope](https://docs.structurizr.com/workspaces/scope) of the Workspace. Determines the main philosophy and focus, i.e., whether the workspace focus on development of a single system, multiple systems, or it is a meta-model. The scope can be:
    - `landscape`: meta model of systems
    - `none`: multiple systems
    - `softwaresystem`: single system


#### Expressions
[Official documentation](https://docs.structurizr.com/dsl/expressions)

To select multiple elements at once, we can use expressions. Most important expressions are:

- `elements.parent==<parent>`: select all elements that have the specified parent


### Syntax Highlighting in VS Code
For syntax highlighting in VS Code, you can use the [Strucurizr extension](https://marketplace.visualstudio.com/items?itemName=ciarant.vscode-structurizr).