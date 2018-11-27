# How the dialogs windows work

## Introduction

Dialog windows are the ones you open through the PD's menu. Like the **message** window, or the **find** window.

It all starts in [pd_menus.tcl](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/pd_menus.tcl)

Let's use the Message dialog (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>) as an example.

Each dialog (Message, Find, Font...) is handled by it's own file. For example, for the message dialog  is handled by [dialog_message.tcl](https://github.com/pure-data/pure-data/blob/master/tcl/dialog_message.tcl).

## Binding the menu item to functionality

[This pd_menus.tcl line](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/pd_menus.tcl#L176) binds the menu item to a proc:

```TCL
$mymenu entryconfigure [_ "Message..."] -command {menu_message_dialog}
```
## One more step - the focused window

the menu_message_dialog [calls another function] but this time passing the focused window

```tcl
proc ::pd_menucommands::menu_message_dialog {} {
    ::dialog_message::open_message_dialog $::focused_window
}
```

which finally brings us to the...

## The dialog_message.tcl

Here is the [open_message_dialog](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/dialog_message.tcl#L48) proc:

```Tcl
# the message panel is opened from the menu and key bindings
proc ::dialog_message::open_message_dialog {mytoplevel} {
    if {[winfo exists .message]} {
        wm deiconify .message
        raise .message
        focus .message
    } else {
        create_dialog $mytoplevel
    }
}
```

which as you can see has to detect if there is already a tcl window named **.message** and raise it if yes or create if no.

### creating the window

When the [create_dialog](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/dialog_message.tcl#L58) proc is called it creates all the tcl stuff related to that window.

Notice it calls [the following line](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/pd_bindings.tcl#L147)
which takes as arguments the toplevel to bind to and the **dialogname** which is arbitrary

```Tcl
::pd_bindings::dialog_bindings .message "message"
```

Then the method automatically binds the Esc and Enter keys to procs given

* dialog_message::ok
* dialog_message::cancel

```Tcl
bind $mytoplevel <KeyPress-Escape>   "dialog_${dialogname}::cancel $mytoplevel"
bind $mytoplevel <KeyPress-Return>   "dialog_${dialogname}::ok $mytoplevel"
bind $mytoplevel <$::modifier-Key-w> "dialog_${dialogname}::cancel $mytoplevel"
```

_that might not be familiar for people with some programming backgrounds. But yeah, you can use a string to tell Tcl which function to call _

Also take notice that there is a [namespace and export call in each dialog tcl file!](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/dialog_message.tcl#L10)

In the case of the message dialog those procs live on the **::dialog_message::** namespace.

```Tcl
namespace eval ::dialog_message:: {
    variable message_history {"pd dsp 1"}
    variable history_position 0

    namespace export open_message_dialog
}
```

## The hotkey

The hotkey is defined in [pd_bindings.tcl](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/pd_bindings.tcl#L87)

```Tcl
 bind all <$::modifier-Shift-Key-J> {menu_send %W hslider}
    bind all <$::modifier-Shift-Key-I> {menu_send %W hradio}
    bind all <$::modifier-Shift-Key-L> {menu_clear_console}
    bind all <$::modifier-Shift-Key-M> {menu_message_dialog}
    bind all <$::modifier-Shift-Key-N> {menu_send %W numbox}
    bind all <$::modifier-Shift-Key-Q> {pdsend "pd quit"}
    bind all <$::modifier-Shift-Key-R> {menu_send %W tidy}
    bind all <$::modifier-Shift-Key-S> {menu_send %W menusaveas}
bind all <$::modifier-Shift-Key-T> {menu_send %W toggle}
```