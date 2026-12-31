fix(menu): find the position again each time the menu is opened

### Description of the problem

`MDDropdownMenu` looks for a position that fits next to its `caller`, and writes the result into its own `position`, `hor_growth` and `ver_growth`. These values are never reset, so they also decide where the menu opens the next time.

If one menu is used for several callers, or the window is resized, the menu opens in the wrong place:

- After it was opened near the right edge once, it grows to the left for every later caller, also where there is enough space on the right.
- With `position: "bottom"`, `"top"` or `"center"`, one caller without enough space turns the position into `"auto"` for good.

### Reproducing the problem

```python
from kivymd.app import MDApp
from kivymd.uix.button import MDButton, MDButtonText
from kivymd.uix.floatlayout import MDFloatLayout
from kivymd.uix.menu import MDDropdownMenu


class Example(MDApp):
    def build(self):
        self.menu = MDDropdownMenu(
            items=[{"text": f"Item {i}"} for i in range(4)]
        )
        return MDFloatLayout(
            *[
                MDButton(
                    MDButtonText(text="Menu"),
                    pos_hint={"center_x": x, "center_y": 0.7},
                    on_release=self.open_menu,
                )
                for x in (0.4, 0.9)
            ]
        )

    def open_menu(self, button):
        self.menu.caller = button
        self.menu.open()


Example().run()
```

Press the left button, the right button and the left button again. The first time the menu opens to the right of the left button. The third time it opens to the left of it. With the change it opens to the right both times.

### Description of Changes

- The menu keeps the values that fit the current caller in private attributes, and starts again from `position`, `hor_growth` and `ver_growth` each time it is opened.
- `position`, `hor_growth` and `ver_growth` keep the values that the application gave them.

One change to be aware of: an application that reads `menu.hor_growth` or `menu.ver_growth` after `open()` to find out where the menu went now gets its own value, `None` by default.

### Code for testing new changes

`python -m pytest kivymd/tests/menu`. The new `test_position.py` fails without the change. I also ran the full suite on Linux (Python 3.12, Kivy 2.3.1): the same tests pass and fail as on master, where `test_ios_glass_behavior.py`, `test_pyinstaller_packaging.py` and `test_setup.py` fail on my machine. I didn't run it on macOS, Windows or a phone. The test opens one menu from four places and compares its position with the one of a new menu.

Assisted by Claude Code
