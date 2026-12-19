# LiquidMinimal theme for Windows 11 Notification Center Styler

A sculpted obsidian liquid-glass theme for Windows 11 Control Center (Quick Settings), Notification Center, Calendar, Media Controls, Jump Lists, and Toast Notifications (CornerRadius=24) that dynamically adapts to your Windows 11 accent color (SystemAccentColor -> Obsidian gradient). Designed as part of the unified **LiquidMinimal** suite alongside the companion [Taskbar](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/blob/main/Themes/LiquidMinimal/README.md) and [Start Menu](https://github.com/ramensoftware/windows-11-start-menu-styling-guide/blob/main/Themes/LiquidMinimal/README.md) themes.

**Author**: [nyaa666](https://github.com/nyaa666)

![LiquidMinimal preview](screenshot.png)

![LiquidMinimal Suite Showcase](showcase.png)

> [!NOTE]
> - Designed for Windows 11 **Dark Mode**.
> - Active Quick Settings tiles, volume/brightness sliders, Calendar Today pill, and glass rim highlights automatically transition from your Windows accent color (**Settings -> Personalization -> Colors**) into obsidian black while preserving high-contrast white labels and icons.

## Manual installation

To import the theme manually, follow these steps:

* Open the **Windows 11 Notification Center Styler** mod in Windhawk.
* Go to the **Settings** tab and select **Textual mode**.
* Copy the content below into the text box and click **Save settings**.

<details>
<summary>Content to import (click to expand)</summary>

```yaml
styleConstants:
  - 'LGMain=<WindhawkBlur BlurAmount="22" TintColor="#800B0C10" TintSaturation="1.60" TintLuminosityOpacity="0.65" FallbackColor="#FF0D0E12"/>'
  - 'LGSection=<WindhawkBlur BlurAmount="18" TintColor="#1C0E1015" TintSaturation="1.45" TintLuminosityOpacity="0.26" FallbackColor="#FF111318"/>'
  - 'LGToast=<WindhawkBlur BlurAmount="24" TintColor="#8C0B0C10" TintSaturation="1.55" TintLuminosityOpacity="0.70" FallbackColor="#FF111217"/>'
  - 'LGRim=<LinearGradientBrush Opacity="0.52" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#FFFFFFFF" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.25"/><GradientStop Color="#22FFFFFF" Offset="0.55"/><GradientStop Color="#240A0B0E" Offset="0.80"/><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="1.0"/></LinearGradientBrush>'
  - 'LGRimSoft=<LinearGradientBrush Opacity="0.38" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#FFFFFFFF" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.28"/><GradientStop Color="#1CFFFFFF" Offset="0.60"/><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="1.0"/></LinearGradientBrush>'
  - 'LGRimHover=<LinearGradientBrush Opacity="0.86" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.45"/><GradientStop Color="#880B0C10" Offset="0.78"/><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="1.0"/></LinearGradientBrush>'
  - 'LGQuickOff=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#18FFFFFF" Offset="0.0"/><GradientStop Color="#1012141A" Offset="0.50"/><GradientStop Color="#0E0A0B0E" Offset="1.0"/></LinearGradientBrush>'
  - 'LGQuickOffHover=<LinearGradientBrush Opacity="0.28" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorDark2}" Offset="0.55"/><GradientStop Color="#FF0B0C10" Offset="1.0"/></LinearGradientBrush>'
  - 'LGQuickOffPressed=<LinearGradientBrush Opacity="0.40" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorDark1}" Offset="0.55"/><GradientStop Color="#FF0D0E12" Offset="1.0"/></LinearGradientBrush>'
  - 'LGQuickOn=<LinearGradientBrush Opacity="0.84" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorDark2}" Offset="0.52"/><GradientStop Color="#FF0A0B0E" Offset="1.0"/></LinearGradientBrush>'
  - 'LGQuickOnHover=<LinearGradientBrush Opacity="0.90" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight1}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorDark1}" Offset="0.52"/><GradientStop Color="#FF0E1015" Offset="1.0"/></LinearGradientBrush>'
  - 'LGQuickOnPressed=<LinearGradientBrush Opacity="0.94" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.50"/><GradientStop Color="#FF12141A" Offset="1.0"/></LinearGradientBrush>'
  - 'LGQuickOnRim=<LinearGradientBrush Opacity="0.85" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.48"/><GradientStop Color="#770A0B0E" Offset="1.0"/></LinearGradientBrush>'
  - 'LGCard=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="#16FFFFFF" Offset="0.0"/><GradientStop Color="#1212141A" Offset="0.48"/><GradientStop Color="#1C090A0D" Offset="1.0"/></LinearGradientBrush>'
  - 'LGFooter=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#1A14161D" Offset="0.0"/><GradientStop Color="#28090A0D" Offset="1.0"/></LinearGradientBrush>'
  - 'LGFooterRim=<LinearGradientBrush Opacity="0.42" StartPoint="0,0" EndPoint="1,0"><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="0.35"/><GradientStop Color="{ThemeResource SystemAccentColorDark1}" Offset="0.70"/><GradientStop Color="#33FFFFFF" Offset="1.0"/></LinearGradientBrush>'
  - 'LGSliderTrack=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#2EFFFFFF" Offset="0.0"/><GradientStop Color="#1EFFFFFF" Offset="1.0"/></LinearGradientBrush>'
  - 'LGSliderFill=<LinearGradientBrush StartPoint="0,0" EndPoint="1,0"><GradientStop Color="#FF0D0E12" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.55"/><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="1.0"/></LinearGradientBrush>'
  - 'LGSliderThumb=<LinearGradientBrush StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.55"/><GradientStop Color="#FF0E1015" Offset="1.0"/></LinearGradientBrush>'
  - 'LGTodayBg=<LinearGradientBrush Opacity="0.84" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColorDark2}" Offset="0.52"/><GradientStop Color="#FF0A0B0E" Offset="1.0"/></LinearGradientBrush>'
  - 'LGTodayRim=<LinearGradientBrush Opacity="0.85" StartPoint="0,0" EndPoint="1,1"><GradientStop Color="{ThemeResource SystemAccentColorLight2}" Offset="0.0"/><GradientStop Color="{ThemeResource SystemAccentColor}" Offset="0.48"/><GradientStop Color="#770A0B0E" Offset="1.0"/></LinearGradientBrush>'
  - 'LGText=<SolidColorBrush Color="#FFFFFFFF" Opacity="0.96"/>'
controlStyles:
  - target: 'Grid#ControlCenterRegion'
    styles:
      - 'Background:=$LGMain'
      - BorderThickness=1.25
      - 'BorderBrush:=$LGRim'
      - CornerRadius=24
      - BackgroundSizing=InnerBorderEdge
  - target: 'Grid#NotificationCenterGrid'
    styles:
      - 'Background:=$LGMain'
      - BorderThickness=1.25
      - 'BorderBrush:=$LGRim'
      - CornerRadius=24
      - BackgroundSizing=InnerBorderEdge
  - target: 'Grid#CalendarCenterGrid'
    styles:
      - 'Background:=$LGMain'
      - BorderThickness=1.25
      - 'BorderBrush:=$LGRim'
      - CornerRadius=24
      - BackgroundSizing=InnerBorderEdge
  - target: 'ContentControl#TogglesGroup > ContentPresenter > ControlCenter.PaginatedGridView > Grid'
    styles:
      - 'Background:=$LGSection'
      - BorderThickness=1
      - 'BorderBrush:=$LGRimSoft'
      - CornerRadius=20
      - 'Margin=8,8,8,6'
      - Padding=0
      - BackgroundSizing=InnerBorderEdge
  - target: 'ContentControl#TogglesGroup > ContentPresenter > ControlCenter.PaginatedGridView > Grid > GridView#RootGridView'
    styles:
      - Margin=0
      - 'Padding=5,6,5,6'
      - HorizontalAlignment=Stretch
  - target: 'ContentControl#TogglesGroup > ContentPresenter > ControlCenter.PaginatedGridView > Grid > GridView#RootGridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid'
    styles:
      - MaximumRowsOrColumns=3
      - Orientation=Horizontal
  - target: 'ContentControl#TogglesGroup > ContentPresenter > ControlCenter.PaginatedGridView > Grid > GridView#RootGridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsWrapGrid > GridViewItem'
    styles:
      - 'Margin=3,4,3,4'
      - Padding=0
  - target: 'Windows.UI.Xaml.Controls.Grid#L1Grid > Border'
    styles:
      - Background=Transparent
  - target: 'QuickActions.AccessibleToggleButton#ToggleButton, ControlCenter.PaginatedToggleButton#ToggleButton'
    styles:
      - BorderThickness=0
      - CornerRadius=16
      - Background=Transparent
      - 'Foreground:=$LGText'
  - target: 'QuickActions.AccessibleToggleButton#SplitL2Button, ControlCenter.PaginatedToggleButton#SplitL2Button, Button#SplitL2Button'
    styles:
      - BorderThickness=0
      - CornerRadius=16
      - Background=Transparent
      - 'Foreground:=$LGText'
  - target: 'ControlCenter.PaginatedToggleButton > ContentPresenter#ContentPresenter@CommonStates, ControlCenter.PaginatedToggleButton > ContentPresenter@CommonStates, QuickActions.AccessibleToggleButton > ContentPresenter#ContentPresenter@CommonStates, QuickActions.AccessibleToggleButton > ContentPresenter@CommonStates, Button#SplitL2Button > ContentPresenter#ContentPresenter@CommonStates, Button#SplitL2Button > ContentPresenter@CommonStates'
    styles:
      - CornerRadius=16
      - BorderThickness=1
      - BackgroundSizing=InnerBorderEdge
      - 'BackgroundTransition:=<BrushTransition Duration="0:0:0.083"/>'
      - 'Background@Normal:=$LGQuickOff'
      - 'Background@PointerOver:=$LGQuickOffHover'
      - 'Background@Pressed:=$LGQuickOffPressed'
      - 'Background@Disabled:=$LGQuickOff'
      - 'Background@Checked:=$LGQuickOn'
      - 'Background@CheckedPointerOver:=$LGQuickOnHover'
      - 'Background@CheckedPressed:=$LGQuickOnPressed'
      - 'Background@CheckedDisabled:=$LGQuickOff'
      - 'BorderBrush@Normal:=$LGRimSoft'
      - 'BorderBrush@PointerOver:=$LGRimHover'
      - 'BorderBrush@Pressed:=$LGRimHover'
      - 'BorderBrush@Disabled:=$LGRimSoft'
      - 'BorderBrush@Checked:=$LGQuickOnRim'
      - 'BorderBrush@CheckedPointerOver:=$LGQuickOnRim'
      - 'BorderBrush@CheckedPressed:=$LGQuickOnRim'
      - 'BorderBrush@CheckedDisabled:=$LGRimSoft'
      - 'Foreground:=$LGText'
      - 'Foreground@Checked:=$LGText'
      - 'Foreground@CheckedPointerOver:=$LGText'
      - 'Foreground@CheckedPressed:=$LGText'
  - target: 'Windows.UI.Xaml.Shapes.Rectangle#HorizontalTrackRect'
    styles:
      - Height=6
      - RadiusX=3
      - RadiusY=3
      - 'Fill:=$LGSliderTrack'
  - target: 'Windows.UI.Xaml.Shapes.Rectangle#HorizontalDecreaseRect'
    styles:
      - Height=6
      - RadiusX=3
      - RadiusY=3
      - 'Fill:=$LGSliderFill'
  - target: 'Windows.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb > Windows.UI.Xaml.Controls.Border'
    styles:
      - CornerRadius=10
      - BorderThickness=1.25
      - 'Background:=$LGSliderThumb'
      - 'BorderBrush:=$LGQuickOnRim'
  - target: 'Grid#FooterGrid'
    styles:
      - 'Background:=$LGFooter'
      - 'BorderThickness=0,1,0,0'
      - 'BorderBrush:=$LGFooterRim'
      - 'CornerRadius=0,0,24,24'
      - BackgroundSizing=InnerBorderEdge
  - target: 'Button[AutomationProperties.AutomationId=Microsoft.QuickAction.Battery], Button#FooterButton, Button[AutomationProperties.AutomationId=Microsoft.QuickAction.Volume], Button#VolumeL2Button'
    styles:
      - CornerRadius=12
  - target: 'Border#ItemOpaquePlating'
    styles:
      - 'Background:=$LGCard'
      - BorderThickness=1
      - 'BorderBrush:=$LGRimSoft'
      - CornerRadius=16
      - BackgroundSizing=InnerBorderEdge
  - target: ActionCenter.FlexibleItemView
    styles:
      - CornerRadius=16
  - target: 'Grid#NotificationCenterTopBanner'
    styles:
      - Background=Transparent
      - 'Margin=4,4,4,0'
  - target: 'ScrollViewer#CalendarControlScrollViewer, Border#CalendarHeaderMinimizedOverlay, Grid#FocusGrid'
    styles:
      - Background=Transparent
  - target: 'CalendarView#CalendarControl'
    styles:
      - 'TodayBackground:=$LGTodayBg'
      - 'TodayHoverBackground:=$LGQuickOnHover'
      - 'TodayPressedBackground:=$LGQuickOnPressed'
      - 'TodaySelectedInnerBorderBrush:=$LGTodayRim'
      - 'SelectedBorderBrush:=$LGTodayRim'
      - 'SelectedHoverBorderBrush:=$LGTodayRim'
      - 'SelectedPressedBorderBrush:=$LGTodayRim'
      - 'HoverBorderBrush:=$LGRimHover'
      - 'PressedBorderBrush:=$LGRimHover'
      - 'TodayForeground:=$LGText'
      - 'TodayBlackoutForeground:=$LGText'
      - 'SelectedForeground:=$LGText'
      - 'CalendarItemForeground:=$LGText'
      - CalendarItemCornerRadius=12
  - target: 'CalendarViewDayItem, CalendarViewDayItem > Border'
    styles:
      - CornerRadius=12
  - target: 'Border#ToastBackgroundBorder, Border#ToastBackgroundBorder2'
    styles:
      - 'Background:=$LGToast'
      - BorderThickness=1.25
      - 'BorderBrush:=$LGRim'
      - CornerRadius=20
      - BackgroundSizing=InnerBorderEdge
  - target: 'Grid#ToastContentExpandedGrid'
    styles:
      - CornerRadius=20
  - target: 'Grid#MediaTransportControlsRegion'
    styles:
      - 'Background:=$LGMain'
      - BorderThickness=1.25
      - 'BorderBrush:=$LGRim'
      - CornerRadius=24
      - BackgroundSizing=InnerBorderEdge
  - target: 'Grid#MediaTransportControlsRoot'
    styles:
      - Background=Transparent
  - target: 'Border#JumpListRestyledAcrylic'
    styles:
      - 'Background:=$LGMain'
      - BorderThickness=1.25
      - 'BorderBrush:=$LGRim'
      - CornerRadius=18
      - BackgroundSizing=InnerBorderEdge
  - target: MenuFlyoutPresenter
    styles:
      - 'Background:=$LGMain'
      - BorderThickness=1.25
      - 'BorderBrush:=$LGRim'
      - CornerRadius=16
      - BackgroundSizing=InnerBorderEdge
  - target: 'ControlCenter.PaginatedToggleButton > ContentPresenter > FontIcon, QuickActions.AccessibleToggleButton > ContentPresenter > FontIcon, Button#SplitL2Button > ContentPresenter > FontIcon, ControlCenter.PaginatedToggleButton > ContentPresenter > TextBlock, QuickActions.AccessibleToggleButton > ContentPresenter > TextBlock, Button#SplitL2Button > ContentPresenter > TextBlock'
    styles:
      - 'Foreground:=$LGText'
  - target: 'Windows.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb'
    styles:
      - 'Background:=$LGSliderThumb'
      - 'Foreground:=$LGText'
  - target: 'Windows.UI.Xaml.Shapes.Ellipse#SliderInnerThumb, Ellipse#SliderInnerThumb'
    styles:
      - 'Fill:=$LGText'
  - target: 'Windows.UI.Xaml.Controls.Border#SliderInnerThumb, Border#SliderInnerThumb'
    styles:
      - 'Background:=$LGText'
  - target: 'Windows.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb > Windows.UI.Xaml.Controls.Border > Windows.UI.Xaml.Shapes.Ellipse, Windows.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb > Windows.UI.Xaml.Shapes.Ellipse'
    styles:
      - 'Fill:=$LGText'
```
</details>
