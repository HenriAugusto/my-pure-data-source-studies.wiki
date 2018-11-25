# TCL

### About the boxes

#### when you're typing in an object there are actually two widgets in the canvas.

One is a text one and the other is a rectangle one. The rectangle one has exactly the same tag but with an _"R"_ in the end. You can see it by using PD with the **"-d 1"** command line flag and editing an object.

```tcl
set rectangle "$::current_tag"
append rectangle "R"
    ::pdwindow::post "::current_tag = $::current_tag\n"  ;#just so you can see it
    ::pdwindow::post "rectangle = $rectangle\n"          ;#just so you can see it
$::current_canvas itemconfigure $rectangle -fill red
$::current_canvas itemconfigure $::current_tag -fill blue
```

::current_tag along with ::current_canvas

## How the dialogs work

[proc ::pd_bindings::dialog_bindings {mytoplevel dialogname}](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/pd_bindings.tcl#L147)

takes as an argument the toplevel to bind and the dialogname

The dialog name is passed from each dialog's tcl file.

For example, for the message dialog (<kbd>Ctrl</kbd>/<kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>) is handled by the

[dialog_message.tcl](https://github.com/pure-data/pure-data/blob/master/tcl/dialog_message.tcl) file

the [proc ::dialog_message::create_dialog {mytoplevel}](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/dialog_message.tcl#L58)

creates the dialog and calls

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

Also take notice of the

[namespace and export call in each dialog tcl file!](https://github.com/pure-data/pure-data/blob/7c27aa0ad505bb4802eee3fc40886836c814353f/tcl/dialog_message.tcl#L10)

```Tcl
namespace eval ::dialog_message:: {
    variable message_history {"pd dsp 1"}
    variable history_position 0

    namespace export open_message_dialog
}
```