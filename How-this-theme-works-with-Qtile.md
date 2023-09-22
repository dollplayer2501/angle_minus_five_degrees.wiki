In my case, I use [Qtile](https://qtile.org/) on [EndeavourOS](https://endeavouros.com/), so this is the premise.


## 1. Add this theme's startup script to Qtile's startup script.

My Qtile's startup script is `~/.config/qtile/autostart.sh`.  
And this theme is assumed to be deployed to `~/.config/conky/angle_minus_five_degrees`.

```
~/.config/conky/angle_minus_five_degrees/start.sh & disown
```


## 2. Add a screen that does't dare to do anything to Qtile's virtual screen.

In my case, `~/.config/qtile/modules/groups.py`.  
See `Group 9`.

```
groups = [
  Group('1', position = 1, init = True, persist = True, label = '1.Terminal', layout = 'tile', matches = [Match(wm_class = ['Alacritty'])],),
  Group('2', position = 2, init = False, persist = False, label = '2.Code', layout = 'max', matches = [Match(wm_class = ['code-oss'])],),
    :
  Group('9', position = 9, init = True, persist = True, label = '9.Null', layout = 'max', ),
]
```

With this above, you can jump to a virtual screen for the purpose of not display any application with **Mod + 9**.  
And I don't dare to use Qtile's [`libqtile.widget.Clock()`](https://docs.qtile.org/en/stable/manual/ref/widgets.html?highlight=time#clock)...I don't care.


### 3. Applications that are always used perform transparent processing with the configuration of the applications or Picom.


### 4. For the above...

The terminal and text editor that I mainly use always show the current time transparently, and if I want to know other information, I can get various information with **Mod + 9**.
