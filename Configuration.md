# Separator
Separators are placed between components. Their colors are decided by these component's types. They can be configured as icon from [Nerd Fonts](https://www.nerdfonts.com/) or any length of string.

> e.g. Using icons:
> ```lua
> section_separator = { open = "", close = "" },
> part_separator = { open = "", close = "" },
> ```
> ![separator_as_icon](https://github.com/imsi32/yatline.yazi/assets/81227251/1239d8de-717f-4e2d-a87e-44864d7f67b6)

> e.g. Using string:
> ```lua
> section_separator = { open = "", close = "" },
> part_separator = { open = "<In>", close = "<Out>" },
> ```
> ![separator_as_string](https://github.com/imsi32/yatline.yazi/assets/81227251/cef82843-6338-4bd4-ade4-15688f5c2ada)

# Sections
Each side of either header-line or status-line contains 3 sections. For each section you can set its background and foreground colors in config and in the [‎set_component_style‎](https://github.com/imsi32/yatline.yazi/blob/973d762dd67d49094ad290522d142b6e0223be82/init.lua#L133) function you can use method of [Style](https://yazi-rs.github.io/docs/plugins/layout#style). Moreover, section-a will change its color according to the active tab's mode.

> e.g. Sections style:
> ```lua
> style_a = {
> 	fg = "black",
> 	bg_mode = {
> 		normal = "#a89984",
> 		select = "#d79921",
> 		un_set = "#d65d0e"
> 	}
> },
> style_b = { bg = "#665c54", fg = "#ebdbb2" },
> style_c = { bg = "#3c3836", fg = "#a89984" },
> ```
> ![sections_normal](https://github.com/imsi32/yatline.yazi/assets/81227251/70adcf33-61a6-466b-9b13-4c1c704dbdb7)
> ![sections_select](https://github.com/imsi32/yatline.yazi/assets/81227251/08523d20-f388-437a-884f-c1424bf661dd)
> ![sections_un_set](https://github.com/imsi32/yatline.yazi/assets/81227251/4ff11bf5-d37f-478b-9822-4cbdcf024a20)

# Permissions
These colors are used in permission component.

> e.g. Permission foreground colors:
> ```lua
> permissions_t_fg = "green",
> permissions_r_fg = "yellow",
> permissions_w_fg = "red",
> permissions_x_fg = "cyan",
> permissions_s_fg = "darkgray",
> ```
> ![permissions](https://github.com/imsi32/yatline.yazi/assets/81227251/aa0bab73-daaf-41ca-93b3-99b77eca55e8)

# Tabs
Tab's width can be changed in config. If the tab width is small, there will be no text which will be shown. Otherwise, name of tab's current directory's name will be shown.

> e.g. With name:
> ```lua
> tab_width = 20,
> ```
> ![tabs_normal](https://github.com/imsi32/yatline.yazi/assets/81227251/e0db9ce6-bcaf-4a3d-9f45-e661d70f33f0)

> e.g. With zero width:
> ```lua
> tab_width = 0,
> ```
> ![tabs_zero_width](https://github.com/imsi32/yatline.yazi/assets/81227251/8d09c454-6697-49d5-b81f-2beb5de6a3ba)

# Count
TODO