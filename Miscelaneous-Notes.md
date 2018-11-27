You can't just use

```C
void function(t_canvas *x, t_floatarg arg)
{
   post("my argument was %d: ", arg);
}
```

It will not print correctly. Instead use:

```C
void function(t_canvas *x, t_floatarg arg)
{
   int int_arg = arg;
   post("my argument was %d: ", int_arg);
}
```