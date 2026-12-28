# ChristmasEve theme for Windows 11 Notification Center Styler

Pine-to-midnight panels with a ribbon border for the notification center, calendar, quick settings, media controls, notifications and jump lists.

**Author**: [Remoan-Toumani](https://github.com/Remoan-Toumani)

![Screenshot](screenshot.png)

![Screenshot](screenshotcontrolcenter.png)

## Notes

- Designed for dark mode, and tested on Windows 11 build 26300 at 125% scaling.
- Highlights that follow the Windows accent color look best with a red accent such as `#B01E36`.
- Matching themes: [Taskbar](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/blob/main/Themes/ChristmasEve/README.md), [Start Menu](https://github.com/ramensoftware/windows-11-start-menu-styling-guide/blob/main/Themes/ChristmasEve/README.md), [File Explorer](https://github.com/ramensoftware/windows-11-file-explorer-styling-guide/blob/main/Themes/ChristmasEve/README.md).

## Theme selection

The theme is integrated into the mod and can be selected directly from the mod's
settings:

* Open the Windows 11 Notification Center Styler mod in Windhawk.
* Go to the "Settings" tab.
* Select the theme and save the settings.

## Manual installation

The theme styles can also be imported manually. To do that, follow these steps:

* Open the Windows 11 Notification Center Styler mod in Windhawk.
* Go to the "Settings" tab and select "Textual mode".
* Copy the content below to the text box and click "Save settings".

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
  - 'Panel=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Offset="0" Color="#FA0B3528"/><GradientStop Offset="0.55" Color="#FA0A2230"/><GradientStop Offset="1" Color="#FA0C1B38"/></LinearGradientBrush>'
  - 'Ribbon=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Offset="0" Color="#FFE23B4E"/><GradientStop Offset="0.5" Color="#FFF6CF73"/><GradientStop Offset="1" Color="#FF2FA567"/></LinearGradientBrush>'
controlStyles:
  - target: 'Grid#NotificationCenterGrid'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=16'
  - target: 'Grid#CalendarCenterGrid'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=16'
  - target: 'Grid#ControlCenterRegion'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=16'
  - target: 'Windows.UI.Xaml.Controls.Grid#MediaTransportControlsRegion'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=16'
  - target: 'Border#JumpListRestyledAcrylic'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=14'
  - target: 'MenuFlyoutPresenter > Border'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=12'
  - target: 'Border#ToastBackgroundBorder, Border#ToastBackgroundBorder2'
    styles:
      - 'Background:=$Panel'
      - 'BorderBrush:=$Ribbon'
      - 'BorderThickness=1.5'
      - 'CornerRadius=16'
  - target: 'Grid#ToastContentExpandedGrid'
    styles:
      - 'CornerRadius=16'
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
