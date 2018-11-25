# How the dialogs work

## Introduction

It all starts in

[pd_menus.tcl](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/pd_menus.tcl)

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

Notice it calls [proc ::pd_bindings::dialog_bindings {mytoplevel dialogname}](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/pd_bindings.tcl#L147)


which takes as an argument the toplevel to bind and the **dialogname** which is arbitrary

the [proc ::dialog_message::create_dialog {mytoplevel}](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/dialog_message.tcl#L58)

creates the dialog and calls



Then the method automatically binds the Esc and Enter keys to procs given

* dialog_message::ok
* dialog_message::cancel

```Tcl
bind $mytoplevel <KeyPress-Escape>   "dialog_${dialogname}::cancel $mytoplevel"
bind $mytoplevel <KeyPress-Return>   "dialog_${dialogname}::ok $mytoplevel"
bind $mytoplevel <$::modifier-Key-w> "dialog_${dialogname}::cancel $mytoplevel"
```

_that might not be familiar for people with some programming backgrounds. But yeah, you can use a string to tell Tcl which function to call _

Also take notice of the

[namespace and export call in each dialog tcl file!](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/dialog_message.tcl#L10)

```Tcl
namespace eval ::dialog_message:: {
    variable message_history {"pd dsp 1"}
    variable history_position 0

    namespace export open_message_dialog
}
```