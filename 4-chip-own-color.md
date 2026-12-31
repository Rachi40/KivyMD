fix(chip): give the chip its own background color back

### Description of the problem

A chip with its own `md_bg_color` doesn't always get this color back when it is not marked any more:

- If the chip starts with `active: True`, it gets the default color of the theme.
- If the chip is switched off and on again within half a second, for example with a double tap, it keeps `selected_color`, also after it is switched off.

The chip saves its color as soon as `active` changes. In the first case its `md_bg_color` isn't set yet at this moment, in the second case the chip still has `selected_color`.

### Reproducing the problem

```python
from kivy.clock import Clock
from kivy.lang import Builder

from kivymd.app import MDApp

KV = """
MDChip:
    type: "filter"
    active: True
    theme_bg_color: "Custom"
    md_bg_color: "green"
    selected_color: "red"

    MDChipText:
        text: "Chip"
"""


class Example(MDApp):
    def build(self):
        return Builder.load_string(KV)

    def on_start(self):
        Clock.schedule_once(lambda x: setattr(self.root, "active", False), 2)
        Clock.schedule_once(lambda x: print(self.root.md_bg_color), 4)


Example().run()
```

This prints `[0.96, 0.94, 0.98, 1.0]` (rounded), the default color. With the change it prints `[0.0, 0.5, 0.0, 1.0]`, the green of the chip.

### Description of Changes

The chip saves its color right before it applies the color of the marked state, and only if it isn't marked already.

### Code for testing new changes

`python -m pytest kivymd/tests/chip`. The new `test_selected_color.py` fails without the change. I also ran the full suite on Linux (Python 3.12, Kivy 2.3.1): the same tests pass and fail as on master, where `test_ios_glass_behavior.py`, `test_pyinstaller_packaging.py` and `test_setup.py` fail on my machine. I didn't run it on macOS, Windows or a phone.

Assisted by Claude Code
