# String-based Components
These components automatically created by a function which takes the string from desired function.

## Custom
A custom parameter lets you create components from the given string in name parameter.

> e.g. A custom component
> ```lua
> {type = "string", custom = true, name = "Hello World!"},
> ```

## Default
### Hovered Name
Create a component that has hovered file's or directory's name.

> e.g.
> ```lua
> {type = "string", custom = false, name = "hovered_name"},
> ```

#### Parameters:
``` lua
--- @param trimmed? boolean Whether to trim the filename if it is too long (default: false)
--- @param max_length? integer Maximum length of the filename (default: 24)
--- @param trim_length? integer Length of each end when trimming (default: 10)
--- @param show_symlink? boolean Whether to show symlink target (default: false)
```

> e.g. With default config parameters
> ```lua
> {type = "string", custom = false, name = "hovered_name", params = { false, 24, 10, false },
> ```

### Hovered Path
Create a component that has hovered file's or directory's path.

> e.g.
> ```lua
> {type = "string", custom = false, name = "hovered_path"},
> ```

#### Parameters:
``` lua
--- @param trimmed? boolean Whether to trim the file path if it is too long (default: false)
--- @param max_length? integer Maximum length of the file path (default: 24)
--- @param trim_length? integer Length of each end when trimming (default: 10)
```

> e.g. With default config parameters
> ```lua
> {type = "string", custom = false, name = "hovered_path", params = { false, 24, 10 },
> ```

### Hovered Size
Create a component that has hovered file's or directory's size.

> e.g.
> ```lua
> {type = "string", custom = false, name = "hovered_size"},
> ```

### Hovered Mime
Create a component that has hovered file's mime.

> e.g.
> ```lua
> {type = "string", custom = false, name = "hovered_mime"},
> ```

### Hovered Ownership
Create a component that has hovered file's user and group ownership. Only for unix-like systems.

> e.g.
> ```lua
> {type = "string", custom = false, name = "hovered_ownership"},
> ```

### Hovered File Extension
Create a component that has hovered file's or directory's extension.

> e.g.
> ```lua
> {type = "string", custom = false, name = "hovered_file_extension"},
> ```

#### Parameters:
``` lua
--- @param show_icon? boolean Whether or not an icon will be shown. (default: false)
```

> e.g. With default config parameters
> ```lua
> {type = "string", custom = false, name = "hovered_file_extension", params = { false },
> ```

### Tab Path
Create a component that has current active tab's path.

> e.g.
> ```lua
> {type = "string", custom = false, name = "tab_path"},
> ```

#### Parameters:
``` lua
--- @param trimmed? boolean Whether to trim the file path if it is too long (default: false)
--- @param max_length? integer Maximum length of the file path (default: 24)
--- @param trim_length? integer Length of each end when trimming (default: 10)
```

> e.g. With default config parameters.
> ```lua
> {type = "string", custom = false, name = "tab_path", params = { false, 24, 10 },
> ```

### Filter Query
Create a component that has filter query.

> e.g.
> ```lua
> {type = "string", custom = false, name = "filter_query"},
> ```

#### Parameters:
``` lua
--- @param key? string Key value that indicates filtered query (default: "filter:")
```

> e.g. With default config parameters.
> ```lua
> {type = "string", custom = false, name = "filter_query", params = { "filter:" },
> ```

### Search Query
Create a component that has search query.

> e.g.
> ```lua
> {type = "string", custom = false, name = "search_query"},
> ```

#### Parameters:
``` lua
--- @param key? string Key value that indicates searched query (default: "search:")
```

> e.g. With default config parameters.
> ```lua
> {type = "string", custom = false, name = "search_query", params = { "search:" },
> ```

### Finder Query
Create a component that has finder query.

> e.g.
> ```lua
> {type = "string", custom = false, name = "finder_query"},
> ```

#### Parameters:
``` lua
--- @param key? string Key value that indicates finded query (default: "find:")
```

> e.g. With default config parameters.
> ```lua
> {type = "string", custom = false, name = "finder_query", params = { "find:" },
> ```

### Tab Mode
Create a component that has active tab's mode.

> e.g.
> ```lua
> {type = "string", custom = false, name = "tab_mode"},
> ```

### Tab Number of Files
Create a component that has number of files in the current active tab.

> e.g.
> ```lua
> {type = "string", custom = false, name = "tab_num_files"},
> ```

### Cursor Position
Create a component that has cursor's position in the current active tab.

> e.g.
> ```lua
> {type = "string", custom = false, name = "cursor_position"},
> ```

### Cursor Percentage
Create a component that has cursor's percentage in the current active tab.

> e.g.
> ```lua
> {type = "string", custom = false, name = "cursor_percentage"},
> ```

### Date
Create a component that has date according to the given format (See [formats](https://www.lua.org/pil/22.1.html)).

#### Parameters:
``` lua
--- @param format string Format for giving desired date or time values.
```

> e.g.
> ```lua
> {type = "string", custom = false, name = "date", params = {"%A, %d %B %Y"}},
> ```

# Coloreds-based Components
Coloreds is an array of pair of string and color. These components used to multi-colorize single component but they can also used with single pair of string and color, too.

## Custom
A custom parameter lets you create components from the given coloreds in name parameter.

> e.g. A custom component
> ```lua
> {type = "coloreds", custom = true, name = {{"Hello ", "red"}, {"World", "green"}}},
> ```

## Default
### Permissions
Create a component that has hovered file's or directory's permissions. Colors of these component can be configured in config. Only for unix-like systems.

> e.g.
> ```lua
> {type = "coloreds", custom = false, name = "permissions"},
> ```
> <img width="95" height="23" alt="permissions" src="https://github.com/user-attachments/assets/323d7dd5-c82e-447e-b2ef-762fd815d69e" />

### Count
Create a component that has number of selected and yanked (copied or cut) files of the active tab. Colors of these component can be configured in config.

> e.g. 
> ```lua
> {type = "coloreds", custom = false, name = "count"},
> ```
> <img width="69" height="23" alt="count" src="https://github.com/user-attachments/assets/b596adfc-bf18-45c3-aa2d-48a60fd30546" /> <br/>
> <img width="69" height="23" alt="count" src="https://github.com/user-attachments/assets/aba06735-e06b-4b96-b044-11bbd10130b2" />

#### Parameters:
``` lua
--- @param filter? boolean Whether or not number of files (or filtered files) will be shown. (default: false)
--- @param zero_check? boolean Whether or not counts will be shown if count is zero. (default: false)
```

> e.g. With default config parameters.
> ```lua
> {type = "string", custom = false, name = "count", params = { false, false },
> ```

> e.g. With additional 'filter' parameter
> ```lua
> {type = "coloreds", custom = false, name = "count", params = { true }},
> ```
> <img width="104" height="23" alt="count" src="https://github.com/user-attachments/assets/151c39ba-d0c4-40b7-a635-38da187513ca" /> <br/>
> <img width="104" height="23" alt="count" src="https://github.com/user-attachments/assets/4fec4b6e-18d4-4403-97f0-b50c7990a542" />

### Task States
Create a component that has number of task states. Colors of these component can be configured in config.

> e.g.
> ```lua
> {type = "coloreds", custom = false, name = "task_states"},
> ```
> <img width="104" height="23" alt="task_states" src="https://github.com/user-attachments/assets/35bdf76b-559e-44e9-b850-1ceecdd99b93" />

#### Parameters:
``` lua
--- @param zero_check? boolean Whether or not counts will be shown if count is zero. (default: false)
```

> e.g. With default config parameters.
> ```lua
> {type = "string", custom = false, name = "task_states", params = { false },
> ```

### String-based Component
Create a component that has a colored string-based component.

#### Parameters:
``` lua
--- @param component_name string String based component's name.
--- @param fg Color Desired foreground color.
--- @param params? table Array of parameters of string based component. It is optional.
```

> e.g.
> ```lua
> {type = "coloreds", custom = false, name = "string_based_component", params = {"date", "blue", {"%A, %d %B %Y"}}},
> ```

# Line-based Components
These components are the most complex components type. They need to manually created and adjusted.

## Custom
A custom parameter lets you create components from the given line in name parameter.

> e.g. A custom component
> ```lua
> {type = "line", custom = true, name = custom_line},
> ```

## Default
### Tabs
Create a component that shows tabs. The side which will be in needs to be written again in params parameter. 

> e.g.
> ```lua
> {type = "line", custom = false, name = "tabs"},
> ```
> <img width="427" height="23" alt="tabs" src="https://github.com/user-attachments/assets/49462529-7e3f-4f6b-b379-4cb02e96f589" /> <br/>
> <img width="427" height="23" alt="tabs" src="https://github.com/user-attachments/assets/cc67d052-7f5d-4a0f-9864-af3daa1c656c" /> <br/>
> <img width="427" height="23" alt="tabs" src="https://github.com/user-attachments/assets/c4c1ae71-f4eb-4858-970c-68b3643830e9" />

#### Parameters:
``` lua
--- @param side? string Left or right side of the either header-line or status-line. (default: "left")
```

> e.g.  With default config parameters.
> ```lua
> {type = "line", custom = false, name = "tabs", params = {"left"}},
> ```
