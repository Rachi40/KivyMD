fix(navigationdrawer): keep one item selected

### Description of the problem

`MDNavigationDrawerItem.selected` doesn't match the item that is highlighted in the menu:

- After a tap on one item and a tap on another item, both have `selected: True`, but only the second one is highlighted.
- A second tap on the highlighted item sets its `selected` to `False`, but the item is still highlighted. A third tap on it is `True` again.
- `selected = False` in the code highlights the item.
- `MDNavigationDrawerItem(selected=True)` in Python ends with `AttributeError: 'NoneType' object has no attribute 'update_items_color'`, because the item isn't in a menu yet.
- After a change of the theme no item is highlighted.

### Reproducing the problem

```python
from kivy.clock import Clock

from kivymd.app import MDApp
from kivymd.uix.navigationdrawer import (
    MDNavigationDrawerItem,
    MDNavigationDrawerItemText,
    MDNavigationDrawerMenu,
)


class Example(MDApp):
    def build(self):
        self.items = [
            MDNavigationDrawerItem(MDNavigationDrawerItemText(text=text))
            for text in ("Inbox", "Outbox")
        ]
        return MDNavigationDrawerMenu(*self.items)

    def on_start(self):
        Clock.schedule_once(self.tap_items, 1)

    def tap_items(self, *args):
        for item in (self.items[0], self.items[1], self.items[1]):
            item.dispatch("on_release")
            print([item.selected for item in self.items])


Example().run()
```

This prints

```
[True, False]
[True, True]
[True, False]
```

With the change it prints

```
[True, False]
[False, True]
[False, True]
```

### Description of Changes

- If an item is selected, the menu sets `selected` of its other items to `False`.
- A tap on the selected item leaves it selected, like in `MDNavigationRail`, `MDNavigationBar` and `MDTabs`.
- The background color of an item is a kv rule that follows `selected`, the indicator colors and the theme. It also works for items that are selected before they are added to a menu.

One change to be aware of: `on_selected` is now also called for the item that is no longer selected.

### Code for testing new changes

`python -m pytest kivymd/tests/navigationdrawer`. The new `test_selected_item.py` fails without the change. I also ran the full suite on Linux (Python 3.12, Kivy 2.3.1): the same tests pass and fail as on master, where `test_ios_glass_behavior.py`, `test_pyinstaller_packaging.py` and `test_setup.py` fail on my machine. I didn't run it on macOS, Windows or a phone.

Assisted by Claude Code
