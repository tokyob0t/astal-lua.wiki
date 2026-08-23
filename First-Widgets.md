## Getting Started

Start by importing the singleton AstalLua.Application instance.

###### init.lua
```lua
local App = require('astal.gtk3.app')
-- Or using Gtk4 if you prefer
local App = require('astal.gtk4.app')

App:start {
    main = function()
        -- create widgets here
    end
}
```  

Then run `luajit init.lua` in the terminal, and that's it! Now you have an Astal instance running written in Lua.  

## Root of every shell component: Window 

Astal apps are composed of widgets. A widget is a piece of UI that has its own logic and style. A widget can be as small as a button or an entire bar. The top level widget is always a [Window](https://aylur.github.io/libastal/astal4/class.Window.html) which will hold all widgets.

###### widget/Bar.lua
```lua
local Widget = require('astal.gtk4.widget')

---@param args { gdkmonitor: Gdk.Monitor }
return function(args)
    return Widget.Window {
        gdkmonitor = args.gdkmonitor,
        anchor = { 'TOP', 'LEFT', 'RIGHT' },
        exclusivity = 'EXCLUSIVE',
        Widget.Label {
            label = 'Example label content',
        },
    }
end
```

###### init.lua
```lua
local App = require('astal.gtk4.app')
local Bar = require('widget.Bar')

App:start {
    main = function()
        for _, gdkmonitor in ipairs(App.monitors) do
            Bar {
                gdkmonitor = gdkmonitor,
            }
        end
    end,
}
```

## Creating and nesting widgets 
Widgets are simply Lua functions that return Gtk widgets, you can nest widgets by passing them as arguments to the table in the function.

###### widget/MyButton.lua
```lua
local Widget = require('astal.gtk4.widget')

return function(text)
    return Widget.Button {
        on_button_pressed = function(_, button)
            if button == Gdk.BUTTON_PRIMARY then
                print('Left click')
            elseif button == Gdk.BUTTON_SECONDARY then
                print('Right click')
            end
        end,
        Widget.Label {
            label = text,
        },
    }
end
```

Now, you should be able to nest it into another widgets.

###### widget/Bar.lua
```lua
 local MyButton = require('widget.MyButton')

 return function(monitor)
     return Widget.Window {
         monitor = monitor,
         anchor = { 'TOP ', 'LEFT ', 'RIGHT' },
         exclusivity = 'EXCLUSIVE',
         Widget.Box {
             Widget.Label {
                 label = 'Click the button',
             },
             MyButton('hi, im a button'),
         },
     }
 end

```

## Widget signal handlers 

You can handle events by defining signal handlers directly in your widgets.  
Any key prefixed with `on_*` will connect to the corresponding signal, while keys prefixed with `on_notify_*` will be connected to property changes:

```lua
local function MyButton()
    return Widget.Button {
        on_button_press = function(_, ...) print(...) end,
        on_notify_label = function(_, value) print("label changed:", value) end,
    }
end
```

> [!NOTE]  
> Keys prefixed with `on_` will connect to a `signal` of the widget. Refer to the [Gtk](https://docs.gtk.org/gtk4/class.Widget.html#signals) and [Astal](https://aylur.github.io/libastal/astal4/index.html) docs to have a full list of them.

## State management 

The state of widgets are handled with Bindings. A [Binding](https://github.com/tokyob0t/astal-lua/wiki/Binding) lets you connect the state of an [object](https://github.com/tokyob0t/astal-lua/wiki/Binding#subscribable-and-connectable-interface) to a widget so it re-renders when that state changes.

Use the bind function to create a Binding object from a Variable or a regular GObject and one of its properties.

Here is an example of a Counter widget that uses a Variable as its state

```lua
local astal = require('astal')
local bind, Variable = astal.bind, astal.Variable
local Widget = require('astal.gtk4.widget')

local function Counter()
    local count = Variable.new(0)

    return Widget.Box {
        Widget.Label {
            label = bind(count):as(tostring),
        },
        Widget.Button {
            label = 'Click to increment',
            on_clicked = function() count:set(count:get() + 1) end,
            -- or
            -- on_clicked = function() count.value = count.value + 1 end,
        },
    }
end
```
> [!NOTE]
> Bindings have an `:as()` method which lets you transform the assigned value. In the case of a Label, its label property expects a string, so it needs to be converted into a string first.

Here is an example of a battery percent label that binds the percentage property of the Battery object from the [Battery Library](https://aylur.github.io/astal/guide/libraries/battery):

```lua
local astal = require('astal')
local bind = astal.bind
local Battery = astal.require('AstalBattery')
local Widget = require('astal.gtk4.widget')

local function BatteryPercentage()
    local bat = Battery.get_default()
    local percentage = bind(bat, 'percentage') * 100

    return Widget.Label {
        label = percentage:as(function(p)
            return string.format('%.0f%%', p)
        end),
    }
end
```

## Dynamic children 
You can also use a `Binding` for `child` and `children` properties.

```lua
local astal = require('astal')
local Variable = astal.Variable
local Widget = require('astal.gtk4.widget')

local child = Variable.new(Widget.Box())

return Widget.Box {
    bind(child),
}
```

```lua
local num = Variable.new(3)

return Widget.Box {
    bind(num):as(function(n)
        local tbl = {}

        for i = 1, n do
            table.insert(tbl, Widget.Button {
                label = tostring(i),
            })
        end

        return tbl
    end),
}
```

> [!TIP]
> Binding children of widgets will implicitly call `:destroy()` on widgets that would be left without a parent. You can opt out of this behavior by setting `no_implicity_destroy` property on the container widget.

> [!NOTE]
> You can pass the followings as children:
> - widgets
> - deeply nested arrays of widgets
> - bindings of widgets
> - bindings of deeply nested arrays of widgets  
> 
> `nil` is the only value that is not rendered and anything not from this list will be coerced into a string and rendered as a label.



## Custom Widgets: `For`  
`For` is a custom widget for rendering dynamic childrens. It takes a Binding that produces a list of items and creates one widget for each item.

Unlike binding the entire children property, For uses a key for each item to keep existing widgets alive when the collection changes. When an item is removed, its widget is destroyed; when a new item is added, its widget is created.

###### widget/Bar/workspaces.lua
```lua
return function()
    return Widget.Box {
        Widget.For {
            key = 'pid',
            -- or
            -- key = function(client)
            --     return client.pid
            -- end,
            each = bind(hyprland, 'clients'),
            render = function(client)
                return Widget.Button {
                    icon_name = client.initial_class,
                }
            end,
        },
    }
end
```
`For` is a shorthand that takes a `Binding`, internally caches its values by key, and maps them to children.
The result is itself a `Binding` containing the mapped children and their cache, allowing existing widgets to be reused instead of recreated.