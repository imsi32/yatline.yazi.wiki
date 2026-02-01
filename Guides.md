# Using Themes

## For Minimal Configurations
> Giving nil for config and then giving theme for theme parameter. 
```lua
local my_theme = require("my-theme"):setup()
require("yatline"):setup(nil, my_theme)
```
> Giving theme as Yatline config.
```lua
local my_theme = require("my-theme"):setup()
require("yatline"):setup(my_theme)
```

## For Both Light and Dark Theme Configurations
```lua
local my_light_theme = require("my-light-theme"):setup()
local my_dark_theme = require("my-dark-theme"):setup()
require("yatline"):setup({
	theme_dark = my_light_theme,
	theme_light = my_dark_theme,
})
```

## For Single Theme Configurations
```lua
local my_theme = require("my-theme"):setup()
require("yatline"):setup({
	theme = my_theme,
})
```

# Using Add-ons
```lua
require("yatline"):setup({
	header_line = {
		left = {
			section_a = {
        			{type = "line", custom = false, name = "tabs", params = {"left"}},
			}
		},
		right = {
			section_a = {
        			{type = "coloreds", custom = true, name = {{" 󰇥 ", "#3c3836"}}},
			},
			section_b = {
        			{type = "coloreds", custom = false, name = "my_add_on_component"},
			},
			section_c = {
        			{type = "coloreds", custom = false, name = "count"},
			}
		}
	},
})
require("my-add-on"):setup()
```

# Using Other Yazi Plugins

Added plugins will be put between section_c of both sides. Yatline cannot manage neither where they can be added nor their customization.

```lua
require("yatline"):setup()
require("my-plugin"):setup()
```

```lua
require("yatline"):setup()
Header:children_add(my_plugin_function, 2000, Header.LEFT)
```

```lua
require("yatline"):setup()
Status:children_add(my_plugin_function, 2000, Status.LEFT)
```

# Using Yazi Lines

To use default Yazi lines instead of Yatline lines. You need to set corresponding line to a empty table.

> This config will use default Yazi header line and default Yatline status line.
```lua
require("yatline"):setup({
	header_line = {},
})
```

> This config will use default Yatline header line and default Yazi status line.
```lua
require("yatline"):setup({
	status_line = {},
})
```

# Making Sections Background Colorless

To make background of sections colorless (like setting [show_background](https://github.com/imsi32/yatline.yazi/wiki/Configuration#background)), you need to set background color to `reset`.

```lua
style_a = {
	fg = "black",
	bg_mode = {
		normal = "reset",
		select = "reset",
		un_set = "reset"
	}
},
style_b = { bg = "reset", fg = "brightwhite" },
style_c = { bg = "reset", fg = "brightwhite" },
```

# Not Setting Color for Coloreds

You can set foreground color to `nil` to use default color.

```lua
{"hello", nil}
```