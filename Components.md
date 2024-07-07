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

### Hovered Path
Create a component that has hovered file's or directory's path.

> e.g.
> ```lua
> {type = "string", custom = false, name = "hovered_path"},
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

### Hovered Path
Create a component that has hovered file's or directory's extension.

> e.g.
> ```lua
> {type = "string", custom = false, name = "hovered_file_extension"},
> ```

### Tab Path
Create a component that has current active tab's path.

> e.g.
> ```lua
> {type = "string", custom = false, name = "tab_path"},
> ```

### Tab Mode
Create a component that has active tab's mode.

> e.g.
> ```lua
> {type = "string", custom = false, name = "tab_mode"},
> ```

### Tab Mode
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

> e.g.
> ```lua
> {type = "string", custom = false, name = "date", params = {"%A, %d %B %Y"}},
> ```

