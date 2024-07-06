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

# Section Style