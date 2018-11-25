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