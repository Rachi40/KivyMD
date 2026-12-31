fix(selectioncontrol): show the switch icon of the current state

### Description of the problem

If `icon_active` or `icon_inactive` of an `MDSwitch` changes, the switch shows the new icon, no matter if it is on or off. A switch that is off shows the icon for "on" after `icon_active` was changed, until the next tap.

### Reproducing the problem

```python
from kivy.clock import Clock

from kivymd.app import MDApp
from kivymd.uix.selectioncontrol import MDSwitch


class Example(MDApp):
    def build(self):
        self.switch = MDSwitch(icon_active="check", icon_inactive="close")
        return self.switch

    def on_start(self):
        Clock.schedule_once(self.change_icon, 1)
        Clock.schedule_once(self.print_icon, 2)

    def change_icon(self, *args):
        self.switch.icon_active = "heart"

    def print_icon(self, *args):
        print(self.switch.active, self.switch.ids.thumb.ids.icon.icon)


Example().run()
```

This prints `False heart`. With the change it prints `False close`.

### Description of Changes

`set_icon()` takes the icon from the current state of the switch: `icon_active` if it is on, `icon_inactive` if it is off.

### Code for testing new changes

`python -m pytest kivymd/tests/selectioncontrol`. The new `test_switch_icon.py` fails without the change. I also ran the full suite on Linux (Python 3.12, Kivy 2.3.1): the same tests pass and fail as on master, where `test_ios_glass_behavior.py`, `test_pyinstaller_packaging.py` and `test_setup.py` fail on my machine. I didn't run it on macOS, Windows or a phone.

Assisted by Claude Code
