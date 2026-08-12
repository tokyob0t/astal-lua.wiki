## LuaRocks

```bash
luarocks install astal
```

## Arch Linux

```bash
paru -S libastal-git libastal-4-git gtk3 gtk4 libastal-lua-git
```

## From source

1. Set up a local Lua/LuaRocks environment with [Hererocks](https://github.com/luarocks/hererocks):

```bash
hererocks venv --lua 5.1 --luarocks ^
source venv/bin/activate
```

2. Install the required dependencies on your system:

   * `libastal-git`
   * `libastal-4-git`
   * `gtk3`
   * `gtk4`

3. Clone the repository:

```bash
git clone https://github.com/tokyob0t/astal-lua.git
cd astal-lua
```

4. Build:

```bash
luarocks --lua-version=5.4 make
```

> [!TIP]
> LGI is officially supported and can be used to interact with GTK from Lua. However, [LuaGObject](https://github.com/vtrlx/LuaGObject) is recommended, as it provides better
> bindings and a more modern interface for working with GObject-based libraries such as Gtk-4.0 and Adw-1.