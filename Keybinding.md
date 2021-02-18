### Keybinding 

New key bindings can be added through `Keybinds.define_{g,p,q}`.  You can
specify key bindings to only execute when you are in the correct scope.  Scope
here refers to Gomu panel, there are 3 different panel in Gomu, playlist, queue
and playingbar. But you can only specify the scope to only **two** panels;
playlist and queue.


For example you want to rebind `quit` to `ctrl_w` in playlist:
```go
Keybinds.define_p("ctrl_w", quit)
```
Remember that `quit` is a [command](./Command.md) which is also is just a function of type
`func()`.

#### Visibility

Global: `Keybinds.define_g`

Playlist: `Keybinds.define_p`

Queue: `Keybinds.define_q`

#### Extending
`Keybinds.define_{g,q,p}` is just a function defined in module Keybinds. The
function accepts two arguments which are keybind and function of type `func()`.

For example you want to override the behaviour when you skip a song in gomu. You
can do this by simply using `Keybinds.replace_g`. 

```go
Keybinds.define_g("n", func() {
    skip()
    info_popup("Skipped a song")
})
```

In the above example, you simply show a popup while still able to skip a song.
