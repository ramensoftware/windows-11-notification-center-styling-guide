# iULayAcrylic theme for Windows 11 Notification Center Styler

One dark acrylic material for jump lists, notification center, calendar, quick settings, media controls, toasts and context menus. Layout is not changed (the transparent inner targets come from the TranslucentShell theme).

The same recipe is used in every piece, so the shell looks like a single surface: blur 24, tint `#202020` at 80%, 1 px border `#26FFFFFF` (white at 15%) and corner radius 8. Companion themes with the same recipe exist for the other styler mods (taskbar flyouts, notification center and jump lists, Start menu, File Explorer menus, Settings).

**Author**: [weslleyrufinow](https://github.com/weslleyrufinow)

![Screenshot](screenshot.png)

## Notes

- Designed and tested for dark mode on Windows 11 26H2 (build 26300), Windows 11 Notification Center Styler version 1.8.
- To change the material, replace `TintOpacity="0.8"` (and `TintColor`) in all targets.

## Manual installation

To import the theme manually, follow these steps:

* Open the **Windows 11 Notification Center Styler** mod in Windhawk.
* Go to the **Settings** tab and select **Textual mode**.
* Copy the content below into the text box and click **Save settings**.

<details>
<summary>Content to import (click to expand)</summary>

```yaml
controlStyles:
  - target: 'Border#JumpListRestyledAcrylic'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Grid#NotificationCenterGrid'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Grid#CalendarCenterGrid'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Grid#ControlCenterRegion'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Windows.UI.Xaml.Controls.Grid#MediaTransportControlsRegion'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'Border#ToastBackgroundBorder, Border#ToastBackgroundBorder2'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'MenuFlyoutPresenter > Border'
    styles:
      - 'Background:=<WindhawkBlur BlurAmount="24" TintColor="#202020" TintOpacity="0.8" />'
      - 'BorderBrush=#26FFFFFF'
      - 'BorderThickness=1'
      - 'CornerRadius=8'
  - target: 'ScrollViewer#CalendarControlScrollViewer'
    styles:
      - 'Background=Transparent'
  - target: 'Border#CalendarHeaderMinimizedOverlay'
    styles:
      - 'Background=Transparent'
  - target: 'ActionCenter.FocusSessionControl#FocusSessionControl > Grid#FocusGrid'
    styles:
      - 'Background=Transparent'
  - target: 'Windows.UI.Xaml.Controls.Grid#L1Grid > Border'
    styles:
      - 'Background=Transparent'
  - target: 'Grid#MediaTransportControlsRoot'
    styles:
      - 'Background=Transparent'
  - target: 'ContentPresenter#PageContent'
    styles:
      - 'Background=Transparent'
  - target: 'ContentPresenter#PageContent > Grid > Border'
    styles:
      - 'Background=Transparent'
  - target: 'QuickActions.ControlCenter.AccessibleWindow#PageWindow > ContentPresenter > Grid#FullScreenPageRoot'
    styles:
      - 'Background=Transparent'
  - target: 'QuickActions.ControlCenter.AccessibleWindow#PageWindow > ContentPresenter > Grid#FullScreenPageRoot > ContentPresenter#PageHeader'
    styles:
      - 'Background=Transparent'
  - target: 'ScrollViewer#ListContent'
    styles:
      - 'Background=Transparent'
  - target: 'ActionCenter.FlexibleToastView#FlexibleNormalToastView'
    styles:
      - 'Background=Transparent'
```

</details>
