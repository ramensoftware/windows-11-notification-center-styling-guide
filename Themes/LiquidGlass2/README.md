# LiquidGlass theme for Windows 11 Notification Center Styler

**Author**: [MohsinHasan](https://github.com/mohsinhasanpc)

> [!NOTE]
> Windows version theme is based on: 26300.10075,
> might cause some issues on older versions.

## Notification Center

![Control Center](screenshotcontrolcenter.png)
![Notification Center](screenshotnotificationcenter.png)
![Empty / DND Notification Center](screenshotdndnotificationcenter.png)
![Notification Popups](screenshotnotifications.png)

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
  - Glass=<WindhawkBlur BlurAmount="5" TintColor="{ThemeResource SystemChromeMediumColor}" TintOpacity="0.1" />
  - BorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50808080" Offset="0.0" /><GradientStop Color="#50404040" Offset="0.25" /><GradientStop Color="#50808080" Offset="1" /></LinearGradientBrush>
  - BorderBrush2=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource SystemChromeHighColor}" Offset="0.0" /><GradientStop Color="{ThemeResource SystemChromeLowColor}" Offset="0.15" /><GradientStop Color="{ThemeResource SystemChromeHighColor}" Offset="0.95" /></LinearGradientBrush>
  - overlay=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.2" />
  - overlay2=<WindhawkBlur BlurAmount="8" TintColor="#80353535"/>
  - CornerRadius=25
  - CR2=14
  - CR3=12
  - BorderThickness=0.3,1,0.3,1
  - ElementBG=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.5" />
  - ElementBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50808080" Offset="1" /><GradientStop Color="#50606060" Offset="0.15" /></LinearGradientBrush>
  - ElementCornerRadius=20
  - ElementBorderThickness=0.3,0.5,0.3,1
  - ElementSysColor=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="1" />
  - ElementSysColor2=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight2}" Opacity="1" />
  - ElementSysColor3=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight3}" Opacity="1" />
  - ElementSysColor4=<SolidColorBrush Color="{ThemeResource SystemAccentColorDark1}" Opacity="1" />
  - GlassDark=<WindhawkBlur BlurAmount="5" TintColor="#200F0F0F" TintSaturation="1.25" />
  - GlassDarkBottomTray=<WindhawkBlur BlurAmount="11" TintColor="#50404040" TintSaturation="1.5"/>
  - ExpandedControlBG=<WindhawkBlur BlurAmount="1" TintColor="#4C1E1E1E"/>
  - TurnedOnBg=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="1" />
  - TurnedOffBg=<WindhawkBlur BlurAmount="12" TintColor="#40909090" TintSaturation="1.5" />
controlStyles:
  - target: Grid#LayoutRoot
    styles:
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: Border#BackgroundBorder
    styles:
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: MenuFlyoutPresenter[1] > Border
    styles:
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="30" FromVerticalOffset="-40" /></TransitionCollection>
      - // Main right-click / "..." flyout animation (skips subflyouts)
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > StackPanel
    styles:
      - ChildrenTransitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="False" FromHorizontalOffset="-30" FromVerticalOffset="20" /></TransitionCollection>
      - // Menu item entrance animation inside right-click / "..." flyouts
  - target: ActionCenter.NotificationListView#MainListView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel
    styles:
      - ChildrenTransitions:=<TransitionCollection><RepositionThemeTransition /></TransitionCollection>
      - // Smoothly shifts remaining notifications when one is dismissed
  - target: JumpViewUI.SystemItemListViewItem > Grid#LayoutRoot, JumpViewUI.JumpListListViewItem > Grid#LayoutRoot
    styles:
      - Transitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="False" FromHorizontalOffset="-30" FromVerticalOffset="20" /></TransitionCollection>
      - // Win+X-style slide-in for all Jump List items (recent/tasks + app/pin/close)
  - target: Windows.UI.Xaml.Controls.ContentPresenter
    styles:
      - BorderThickness=0
  - target: Windows.UI.Xaml.Controls.Control > Windows.UI.Xaml.Controls.Border
    styles:
      - CornerRadius=20
  - target: Windows.UI.Xaml.Controls.ContentPresenter > Windows.UI.Xaml.Controls.Border
    styles:
      - BorderThickness=0
      - Background=Transparent
      - // Bottom tray for expanded sections of "Bluetooth", "Accessibility", "Project" & "Select a sound output"
  - target: Windows.UI.Xaml.Controls.ScrollContentPresenter#ScrollContentPresenter
    styles:
      - Margin=1,0,2,0
      - // Entire inside content of notification panel, calender
  - target: Windows.UI.Xaml.Controls.Primitives.ScrollBar#VerticalScrollBar
    styles:
      - Visibility=1
      - // Scrollbar inside the expanded sections of each quick settings like wifi Bluetooth etc
  - target: Windows.UI.Xaml.Controls.ListViewItem
    styles:
      - CornerRadius=20
      - // Controls bg of some elements inside expanded sections of wifi & "select a sound output" (i.e. wifi names & some button ins select a sound output option)
  - target: Grid#RootGrid
    styles:
      - MinHeight=0
  - target: Grid#NotificationCenterGrid
    styles:
      - Background:=$GlassDark
      - BorderThickness=$BorderThickness
      - CornerRadius=45
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#60D3D3D3" Offset="0.2" /><GradientStop Color="#1FD3D3D3" Offset="0.35" /><GradientStop Color="#30797979" Offset="0.65" /><GradientStop Color="#653A3A3A" Offset="0.8" /><GradientStop Color="#653A3A3A" Offset="1" /></LinearGradientBrush>
  - target: Grid#NotificationCenterTopBanner
    styles:
      - Background:=$GlassDarkBottomTray
      - CornerRadius=25.5
      - Margin=10,10,10,5
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#60C0C0C0" Offset="0.0" /><GradientStop Color="#50303030" Offset="0.2" /><GradientStop Color="#70101010" Offset="0.5" /><GradientStop Color="#50303030" Offset="0.8" /><GradientStop Color="#60C0C0C0" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1.2,1,1.2,1
      - // Top "Notification" headin at very top of notification panel
  - target: Button#ClearAll
    styles:
      - AccessKey=x
      - CornerRadius=13
      - // "Clear All" button at top of notification panel
  - target: Button#ClearAll > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background@Normal:=<WindhawkBlur BlurAmount="0" TintColor="#49D3D3D3" TintSaturation="1.5"/>
      - Background@PointerOver:=<WindhawkBlur BlurAmount="0" TintColor="#A5C42B1C" TintSaturation="1.5" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="0" TintColor="#D09A1B12" TintSaturation="1.5" />
      - Background@Disabled:=<WindhawkBlur BlurAmount="0" TintColor="#25D3D3D3" TintSaturation="1.5"/>
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#90FFFFFF" Offset="0.0" /><GradientStop Color="#70202020" Offset="0.35" /><GradientStop Color="#70202020" Offset="0.65" /><GradientStop Color="#90FFFFFF" Offset="1" /></LinearGradientBrush>
      - CornerRadius=13
      - RenderTransform:=<ScaleTransform ScaleX="1.15" ScaleY="1.15" />
      - RenderTransformOrigin=0.5,0.5
      - Margin=5
      - Padding=7,2,7,3
      - // Controls Bg, border, etc of "Clear All" button at top of notification panel
  - target: Windows.UI.Xaml.Controls.Primitives.ToggleButton#DoNotDisturbButton
    styles:
      - CornerRadius=13
      - // "DND" button at Top of Notification Panel
  - target: Windows.UI.Xaml.Controls.Primitives.ToggleButton#DoNotDisturbButton > Windows.UI.Xaml.Controls.Grid@CommonStates > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - Background@Normal:=<WindhawkBlur BlurAmount="0" TintColor="#50C3C3C3" TintSaturation="1.5"/>
      - Background@PointerOver:=<WindhawkBlur BlurAmount="0" TintColor="#49D3D3D3" TintSaturation="1.5"/>
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.18" />
      - Background@Disabled:=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.12" />
      - Background@Checked:=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="0.9" />
      - Background@CheckedPointerOver:=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight2}" Opacity="1" />
      - Background@CheckedPressed:=<SolidColorBrush Color="{ThemeResource SystemAccentColorDark1}" Opacity="0.9" />
      - Background@CheckedDisabled:=<SolidColorBrush Color="{ThemeResource SystemAccentColorLight1}" Opacity="0.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#90FFFFFF" Offset="0.0" /><GradientStop Color="#70202020" Offset="0.35" /><GradientStop Color="#70202020" Offset="0.65" /><GradientStop Color="#90FFFFFF" Offset="1" /></LinearGradientBrush>
      - CornerRadius=13
      - RenderTransform:=<ScaleTransform ScaleX="1.22" ScaleY="1.2" />
      - RenderTransformOrigin=0.5,0.5
      - // Conntrols Bg, border, etc of "DND" button at Top of Notification Panel
  - target: ScrollViewer > ScrollContentPresenter > Border > Frame > ContentPresenter > ActionCenter.NotificationCenterPage > Grid#RootGrid > Grid#RootContent > Grid#NotificationCenterGrid > ActionCenter.NotificationCenterView#NotificationCenterView > Grid#MainGrid > TextBlock#NoNotificationsTextBlock
    styles:
      - RenderTransform:=<ScaleTransform ScaleX="1.25" ScaleY="1.25" />
      - RenderTransformOrigin=0.5,0.5
  - target: ActionCenter.NotificationListViewItem
    styles:
      - Margin=5,2,5,3
      - // margin for content inside notification panel
  - target: ActionCenter.FlexibleItemView
    styles:
      - CornerRadius=16
  - target: Windows.UI.Xaml.Controls.ListViewHeaderItem
    styles:
      - Margin=50,6,50,2
      - CornerRadius=8
      - Height=35
      - // Control the height & width of the app name/heading of notifications inside notification panel
  - target: Windows.UI.Xaml.Controls.Grid#RootGrid > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - Background:=<WindhawkBlur BlurAmount="13" TintColor="#4ABFBFBF"/>
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D9D9D9" Offset="0.0" /><GradientStop Color="#506F6F6F" Offset="0.4" /><GradientStop Color="#50656565" Offset="0.65" /><GradientStop Color="#65303030" Offset="1" /></LinearGradientBrush>
      - CornerRadius=18
      - // Controls the background of the app name of notifications in notification panel
  - target: Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border#ItemOpaquePlating
    styles:
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="#80303030"/>
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#506F6F6F" Offset="0.35" /><GradientStop Color="#50656565" Offset="0.65" /><GradientStop Color="#65090909" Offset="1" /></LinearGradientBrush>
      - CornerRadius=25,25,30,30
      - // Main background of Notifications inside notification panel
  - target: Windows.UI.Xaml.Controls.Grid#StandardHeroContainer
    styles:
      - Margin=12,0,12,25
      - Padding=0,0,0,-25
      - CornerRadius=20
      - // Thumbnail or a layer inside the notification in notification panel
  - target: Windows.UI.Xaml.Controls.Button#SettingsButton
    styles:
      - CornerRadius=15
      - Margin=0,0,4,0
      - // Three dots (...) button on toast notification popups
  - target: Windows.UI.Xaml.Controls.Button#SettingsButton > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border#Border
    styles:
      - CornerRadius=15
      - Margin=0
      - Background:=<WindhawkBlur BlurAmount="11" TintColor="#50303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#79D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#79C1C1C1" Offset="1" /></LinearGradientBrush>
      - RenderTransform:=<ScaleTransform ScaleX="1.12" ScaleY="1.1" />
      - RenderTransformOrigin=0.5,0.5
  - target: Windows.UI.Xaml.Controls.Button#DismissButton
    styles:
      - CornerRadius=15
      - Margin=0,0,10,0
      - // Dismiss (X) button on toast notification popups
  - target: Windows.UI.Xaml.Controls.Button#DismissButton > Windows.UI.Xaml.Controls.Grid@CommonStates > Windows.UI.Xaml.Controls.Border#Border
    styles:
      - CornerRadius=15
      - Margin=0
      - Background:=<WindhawkBlur BlurAmount="11" TintColor="#50303030" TintSaturation="1.5" />
      - Background@PointerOver:=<WindhawkBlur BlurAmount="11" TintColor="#A5C42B1C" TintSaturation="1.5" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="11" TintColor="#D09A1B12" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#79D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#79C1C1C1" Offset="1" /></LinearGradientBrush>
      - RenderTransform:=<ScaleTransform ScaleX="1.12" ScaleY="1.1" />
      - RenderTransformOrigin=0.5,0.5
  - target: Grid#TitleGrid > Windows.UI.Xaml.Controls.Button#SettingsButton
    styles:
      - CornerRadius=15
      - Margin=0,10,4,0
      - // Three dots (...) button on notification cards inside Win+N
  - target: Grid#TitleGrid > Windows.UI.Xaml.Controls.Button#SettingsButton > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border#Border
    styles:
      - CornerRadius=15
      - Margin=0
      - Background:=<WindhawkBlur BlurAmount="11" TintColor="#30D3D3D3" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#79D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#79C1C1C1" Offset="1" /></LinearGradientBrush>
      - RenderTransform:=<ScaleTransform ScaleX="1.3" ScaleY="1.25" />
      - RenderTransformOrigin=0.5,0.5
  - target: Grid#TitleGrid > Windows.UI.Xaml.Controls.Button#DismissButton
    styles:
      - CornerRadius=15
      - Margin=-10,10,10,0
      - // Dismiss (X) button on notification cards inside Win+N
  - target: Grid#TitleGrid > Windows.UI.Xaml.Controls.Button#DismissButton > Windows.UI.Xaml.Controls.Grid@CommonStates > Windows.UI.Xaml.Controls.Border#Border
    styles:
      - CornerRadius=15
      - Margin=0
      - Background:=<WindhawkBlur BlurAmount="11" TintColor="#30D3D3D3" TintSaturation="1.5" />
      - Background@PointerOver:=<WindhawkBlur BlurAmount="11" TintColor="#B5C42B1C" TintSaturation="1.5" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="11" TintColor="#D09A1B12" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#79D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#79C1C1C1" Offset="1" /></LinearGradientBrush>
      - RenderTransform:=<ScaleTransform ScaleX="1.3" ScaleY="1.25" />
      - RenderTransformOrigin=0.5,0.5
  - target: Grid#GroupGrid > Windows.UI.Xaml.Controls.Button#SettingsButton
    styles:
      - CornerRadius=15
      - Margin=0
      - // Three dots (...) button inside app group header pill
  - target: Grid#GroupGrid > Windows.UI.Xaml.Controls.Button#SettingsButton > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border#Border
    styles:
      - CornerRadius=15
      - Margin=0
      - Background:=<WindhawkBlur BlurAmount="11" TintColor="#50303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#79D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#79C1C1C1" Offset="1" /></LinearGradientBrush>
      - RenderTransform:=<ScaleTransform ScaleX="0.85" ScaleY="0.9" />
      - RenderTransformOrigin=0.5,0.5
  - target: Grid#GroupGrid > Windows.UI.Xaml.Controls.Button#DismissButton
    styles:
      - CornerRadius=15
      - Margin=0
      - // Dismiss (X) button inside app group header pill
  - target: Grid#GroupGrid > Windows.UI.Xaml.Controls.Button#DismissButton > Windows.UI.Xaml.Controls.Grid@CommonStates > Windows.UI.Xaml.Controls.Border#Border
    styles:
      - CornerRadius=15
      - Margin=-10,0,10,0
      - Background:=<WindhawkBlur BlurAmount="11" TintColor="#50303030" TintSaturation="1.5" />
      - Background@PointerOver:=<WindhawkBlur BlurAmount="11" TintColor="#B5C42B1C" TintSaturation="1.5" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="11" TintColor="#D09A1B12" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#79D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#79C1C1C1" Offset="1" /></LinearGradientBrush>
      - RenderTransform:=<ScaleTransform ScaleX="0.85" ScaleY="0.9" />
      - RenderTransformOrigin=0.5,0.5
  - target: Windows.UI.Xaml.Controls.Border#FocusVisual
    styles:
      - CornerRadius=15
  - target: Grid#StandardHeroContainer > Image
    styles:
      - // Left for future edits
  - target: ScrollViewer > ScrollContentPresenter > Border > Frame > ContentPresenter > ActionCenter.NotificationCenterPage > Grid#RootGrid > Grid#RootContent > Grid#NotificationCenterGrid > ActionCenter.NotificationCenterView#NotificationCenterView > Grid#MainGrid > ActionCenter.NotificationListView#MainListView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > ActionCenter.NotificationListViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter > ActionCenter.FlexibleItemView > Grid#MainGrid > Grid#ItemGrid > ActionCenter.NotificationContentView#NotificationContentView > Grid#ContentGrid > Grid#TitleGrid > ActionCenter.ExpandButtonView#ExpandButtonView > Button#ExpandButton > Grid > Border#Border > ContentPresenter#ContentPresenter > StackPanel
    styles:
      - Margin=10,1,0,0
  - target: Button#VerbButton
    styles:
      - ActualHeight=>VerbHyt
  - target: Button#VerbButton > ContentPresenter#ContentPresenter
    styles:
      - CornerRadius={{ max(17, min(34, VerbHyt * 0.5)) }}
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource SystemAccentColorLight1}" TintOpacity="0.5"/>
      - Background@PointerOver:=<WindhawkBlur BlurAmount="0" TintColor="#90AFAFAF"/>
      - Background@Pressed:=<WindhawkBlur BlurAmount="0" TintColor="#90AFAFAF"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#40FFFFFF" Offset="0.0" /><GradientStop Color="#40202020" Offset="0.3" /><GradientStop Color="#40202020" Offset="0.7" /><GradientStop Color="#40FFFFFF" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - MinHeight=40
  - target: Grid#CalendarCenterGrid
    styles:
      - Background:=$GlassDark
      - BorderThickness=1,1,1,1
      - CornerRadius=30
      - Margin=0,5,0,5
      - MinHeight=60
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#60D3D3D3" Offset="0.2" /><GradientStop Color="#1FD3D3D3" Offset="0.35" /><GradientStop Color="#30797979" Offset="0.65" /><GradientStop Color="#653A3A3A" Offset="0.8" /><GradientStop Color="#653A3A3A" Offset="1" /></LinearGradientBrush>
  - target: ScrollViewer#CalendarControlScrollViewer
    styles:
      - Background:=$ElementBG
      - CornerRadius=30
      - Margin=-10,11,-10,-14
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50696969" Offset="0.5" /><GradientStop Color="#653C3C3C" Offset="1" /></LinearGradientBrush>
      - BorderThickness=0.3,0.5,0.3,0.5
  - target: Border#CalendarHeaderMinimizedOverlay
    styles:
      - Background:=$GlassDarkBottomTray
      - CornerRadius=21
      - Margin=-9,-5,-9,-4
      - Height=45
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#49D3D3D3" Offset="0.0" /><GradientStop Color="#60252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#60252525" Offset="0.72" /><GradientStop Color="#49C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
  - target: Windows.UI.Xaml.Controls.StackPanel#CalendarHeader
    styles:
      - Margin=6,2,0,0
      - // that day,date,month heading on very top of calender pill & expanded calender
  - target: Button#ExpandCollapseButton@CommonStates
    styles:
      - AccessKey=e
      - // Expand or collapse button in notification panel's bottom tray for expansion/collapse of full calender
  - target: Button#ExpandCollapseButton > ContentPresenter#ContentPresenter
    styles:
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="#49D3D3D3"/>
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#90FFFFFF" Offset="0.0" /><GradientStop Color="#70202020" Offset="0.35" /><GradientStop Color="#70202020" Offset="0.65" /><GradientStop Color="#90FFFFFF" Offset="1" /></LinearGradientBrush>
      - CornerRadius=13
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.15" />
      - RenderTransformOrigin=0.5,0.5
      - // Expand or collapse button in notification panel's bottom tray for expansion/collapse of full calender
  - target: CalendarView#CalendarControl > Border > Grid > Grid > Button#HeaderButton > ContentPresenter#Text
    styles:
      - CornerRadius=15
      - // "Month,Year" button inside expanded calender section
  - target: CalendarView#CalendarControl > Border > Grid > Grid > Button#PreviousButton > ContentPresenter#Text
    styles:
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="#49D3D3D3"/>
      - CornerRadius=25
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#90FFFFFF" Offset="0.0" /><GradientStop Color="#70202020" Offset="0.35" /><GradientStop Color="#70202020" Offset="0.65" /><GradientStop Color="#90FFFFFF" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - RenderTransform:=<ScaleTransform ScaleX="1.05" ScaleY="1" />
      - RenderTransformOrigin=0.5,0.5
      - // Previous button inside expanded section of calender
  - target: CalendarView#CalendarControl > Border > Grid > Grid > Button#NextButton > ContentPresenter#Text
    styles:
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="#49D3D3D3"/>
      - CornerRadius=25
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#90FFFFFF" Offset="0.0" /><GradientStop Color="#70202020" Offset="0.35" /><GradientStop Color="#70202020" Offset="0.65" /><GradientStop Color="#90FFFFFF" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - RenderTransform:=<ScaleTransform ScaleX="1.05" ScaleY="1" />
      - RenderTransformOrigin=0.5,0.5
      - // Next Button inside expanded section of calender
  - target: Windows.UI.Xaml.Controls.Grid#WeekDayNames
    styles:
      - Background:=$ElementSysColor
      - CornerRadius=21
      - Margin=4,0,4,0
      - // Week days names pill inside expanded calender section
  - target: Windows.UI.Xaml.Controls.CalendarViewDayItem
    styles:
      - CornerRadius=10
  - target: Windows.UI.Xaml.Controls.CalendarViewDayItem > Windows.UI.Xaml.Controls.Border
    styles:
      - CornerRadius=29
      - Margin=1,2.5,1.5,1.5
      - // text highlight on date number inside calender
  - target: Windows.UI.Xaml.Controls.Primitives.CalendarViewItem
    styles:
      - CornerRadius=20
  - target: ActionCenter.FocusSessionControl#FocusSessionControl > Grid#FocusGrid
    styles:
      - Background:=$GlassDarkBottomTray
      - CornerRadius=24.5
      - Margin=6,7,6,6
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#49D3D3D3" Offset="0.0" /><GradientStop Color="#60252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#60252525" Offset="0.72" /><GradientStop Color="#49C1C1C1" Offset="1" /></LinearGradientBrush>
  - target: ScrollViewer > ScrollContentPresenter > Border > Frame > ContentPresenter > ActionCenter.NotificationCenterPage > Grid#RootGrid > Grid#RootContent > Grid#CalendarCenterGrid > ActionCenter.ClockCalendarView#ClockCalendarView > Grid > Grid#CalendarSection > ActionCenter.FocusSessionControl#FocusSessionControl > Grid#FocusGrid > Grid > Grid#FocusStateGrid > Grid#FocusTimeSelector > Button#DecreaseTimeButton > ContentPresenter#ContentPresenter
    styles:
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="#49D3D3D3"/>
      - CornerRadius=15
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#90FFFFFF" Offset="0.0" /><GradientStop Color="#70202020" Offset="0.35" /><GradientStop Color="#70202020" Offset="0.65" /><GradientStop Color="#90FFFFFF" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.15" />
      - RenderTransformOrigin=0.5,0.5
      - // Decrease time button in focus time tray (which is already inside bottom tray of win+N popup)
  - target: ScrollViewer > ScrollContentPresenter > Border > Frame > ContentPresenter > ActionCenter.NotificationCenterPage > Grid#RootGrid > Grid#RootContent > Grid#CalendarCenterGrid > ActionCenter.ClockCalendarView#ClockCalendarView > Grid > Grid#CalendarSection > ActionCenter.FocusSessionControl#FocusSessionControl > Grid#FocusGrid > Grid > Grid#FocusStateGrid > Grid#FocusTimeSelector > Button#IncreaseTimeButton > ContentPresenter#ContentPresenter
    styles:
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="#49D3D3D3"/>
      - CornerRadius=15
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#90FFFFFF" Offset="0.0" /><GradientStop Color="#70202020" Offset="0.35" /><GradientStop Color="#70202020" Offset="0.65" /><GradientStop Color="#90FFFFFF" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.15" />
      - RenderTransformOrigin=0.5,0.5
      - // Increase time button in focus time tray (which is already inside bottom tray of win+N popup)
  - target: ScrollViewer > ScrollContentPresenter > Border > Frame > ContentPresenter > ActionCenter.NotificationCenterPage > Grid#RootGrid > Grid#RootContent > Grid#CalendarCenterGrid > ActionCenter.ClockCalendarView#ClockCalendarView > Grid > Grid#CalendarSection > ActionCenter.FocusSessionControl#FocusSessionControl > Grid#FocusGrid > Grid > Grid#FocusControlGrid
    styles:
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="#49D3D3D3"/>
      - CornerRadius=14
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#90FFFFFF" Offset="0.0" /><GradientStop Color="#70202020" Offset="0.35" /><GradientStop Color="#70202020" Offset="0.65" /><GradientStop Color="#90FFFFFF" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.2" />
      - RenderTransformOrigin=0.5,0.5
      - // Focus button in focus time tray (which is already inside bottom tray of win+N popup)
  - target: Windows.UI.Xaml.Controls.Grid#ControlCenterRegion
    styles:
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#200F0F0F" TintSaturation="1.3" />
      - CornerRadius=45
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#65D9D9D9" Offset="0.0" /><GradientStop Color="#50D3D3D3" Offset="0.02" /><GradientStop Color="#1A292929" Offset="0.2" /><GradientStop Color="#10393939" Offset="0.75" /><GradientStop Color="#453A3A3A" Offset="0.85" /><GradientStop Color="#65A0A0A0" Offset="1" /></LinearGradientBrush>
      - Height=Auto
  - target: Grid#ControlCenterRegion
    styles:
      - Grid.Row=1
  - target: Windows.UI.Xaml.Controls.Grid#L1Grid > Border
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#25D3D3D3" Offset="0" /><GradientStop Color="#12A0A0A0" Offset="0.015" /><GradientStop Color="#12707070" Offset="0.025" /><GradientStop Color="#00000000" Offset="0.06" /><GradientStop Color="#00000000" Offset="1" /></LinearGradientBrush>
      - // A layer that controls background of only first page (exclude expanded sections) of win+a popup but without bottom tray
  - target: ControlCenter.PaginatedToggleButton#ToggleButton
    styles:
      - CornerRadius=24
  - target: ControlCenter.PaginatedToggleButton#SplitL2Button
    styles:
      - CornerRadius=16
  - target: ControlCenter.PaginatedToggleButton#ToggleButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=24
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0.4,0" EndPoint="0.6,1"><GradientStop Color="#40D3D3D3" Offset="0.0" /><GradientStop Color="#2C696969" Offset="0.3" /><GradientStop Color="#40303030" Offset="0.45" /><GradientStop Color="#40303030" Offset="0.55" /><GradientStop Color="#2C696969" Offset="0.7" /><GradientStop Color="#40C1C1C1" Offset="1" /></LinearGradientBrush>
      - // Controls border & corner radius of button in action center like "Wifi", Blueetooth, "Flight mode", "Accessibility", "Energy Saver", "Live captions", ""Night light", "Mobile hotspot", "Nearby sharing", "Cast", "Project"
  - target: ControlCenter.PaginatedToggleButton#ToggleButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background@Normal:=$TurnedOffBg
      - Background@PointerOver:=$TurnedOffBg
      - Background@Pressed:=$TurnedOffBg
      - Background@Disabled:=$TurnedOffBg
      - Background@Checked:=$TurnedOnBg
      - Background@CheckedPointerOver:=$TurnedOnBg
      - Background@CheckedPressed:=$TurnedOnBg
      - Background@CheckedDisabled:=$TurnedOnBg
  - target: ControlCenter.PaginatedToggleButton#SplitL2Button > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=16
      - BorderThickness=$ElementBorderThickness
      - BorderBrush:=$ElementBorderBrush
      - Margin=3,6,4,6
      - // Controls corner radius & shape of ">" button beside wifi & bluetooth buttons in action center; when you click these button expanded section of wifi & bluetooth appear
  - target: ControlCenter.PaginatedToggleButton#SplitL2Button > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background@Normal:=$TurnedOffBg
      - Background@PointerOver:=$TurnedOffBg
      - Background@Pressed:=$TurnedOffBg
      - Background@Disabled:=$TurnedOffBg
      - Background@Checked:=$TurnedOnBg
      - Background@CheckedPointerOver:=$TurnedOnBg
      - Background@CheckedPressed:=$TurnedOnBg
      - Background@CheckedDisabled:=$TurnedOnBg
  - target: Microsoft.UI.Xaml.Controls.PipsPager#QuickActionsPager
    styles:
      - Visibility=0
      - RenderTransform:=<ScaleTransform ScaleX="1.3" ScaleY="1.3" />
      - RenderTransformOrigin=0.5,0.5
      - // The buttons that show current section (top/middle/bottom) of quick controls.
  - target: Windows.UI.Xaml.Controls.Button#NextPageButton
    styles:
      - Visibility=1
      - // Next button in the same "buttons that show current section (top/middle/bottom) of quick controls"
  - target: Windows.UI.Xaml.Controls.Button#PreviousPageButton
    styles:
      - Visibility=1
      - // Previous button in the same "buttons that show current section (top/middle/bottom) of quick controls"
  - target: Windows.UI.Xaml.Controls.Grid#SliderContainer
    styles:
      - Margin=0,-4,0,0
      - // the container that control both the volume & brightnes slider
  - target: ScrollViewer > ScrollContentPresenter > Border > ControlCenter.ControlCenterPage > Grid#RootGrid > Grid#RootContent > Grid#ControlCenterRegion > ControlCenter.ControlCenterView#ControlCenterView > Grid#RootGrid > Grid#L1Grid > ContentControl#SlidersGroup > ContentPresenter > GridView#RootGridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > GridViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root > ContentControl > ContentPresenter > ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Button > ContentPresenter#ContentPresenter > Microsoft.UI.Xaml.Controls.AnimatedIcon#BrightnessPlayer
    styles:
      - RenderTransform:=<ScaleTransform ScaleX="1.1" ScaleY="1.1" />
      - RenderTransformOrigin=0.53,0.53
      - // Controls the brightness icon next to brightness slider
  - target: ScrollViewer > ScrollContentPresenter > Border > ControlCenter.ControlCenterPage > Grid#RootGrid > Grid#RootContent > Grid#ControlCenterRegion > ControlCenter.ControlCenterView#ControlCenterView > Grid#RootGrid > Grid#L1Grid > ContentControl#SlidersGroup > ContentPresenter > GridView#RootGridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > GridViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root > ContentControl > ContentPresenter > ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Button > ContentPresenter#ContentPresenter
    styles:
      - ActualHeight=>BrightnessButtonHyt
      - CornerRadius={{ max(20, min(34, BrightnessButtonHyt * 0.5)) }}
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#65D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#65D0D0D0" Offset="1" /></LinearGradientBrush>
      - // Controls the bg, border, etc of brightness icon next to brightness slider
  - target: ScrollViewer > ScrollContentPresenter > Border > ControlCenter.ControlCenterPage > Grid#RootGrid > Grid#RootContent > Grid#ControlCenterRegion > ControlCenter.ControlCenterView#ControlCenterView > Grid#RootGrid > Grid#L1Grid > ContentControl#SlidersGroup > ContentPresenter > GridView#RootGridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > GridViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root > ContentControl > ContentPresenter > ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Windows.UI.Xaml.Controls.Primitives.ToggleButton > ContentPresenter#ContentPresenter > Microsoft.UI.Xaml.Controls.AnimatedIcon
    styles:
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.2" />
      - RenderTransformOrigin=0.5,0.5
      - // Controls the volume speaker button next to volume slider
  - target: ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Windows.UI.Xaml.Controls.Primitives.ToggleButton > ContentPresenter#ContentPresenter
    styles:
      - ActualHeight=>VolButtonHyt
      - CornerRadius={{ max(20, min(34, VolButtonHyt * 0.5)) }}
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#65D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#65D0D0D0" Offset="1" /></LinearGradientBrush>
      - // Controls the bg, border, etc of volume speaker button next to volume slider (it's used to turn off/on sound with a click)
  - target: Windows.UI.Xaml.Shapes.Rectangle#HorizontalTrackRect
    styles:
      - Height=20
      - Fill:=$overlay
      - RadiusY=10
      - RadiusX=10
      - Margin=0,-2,20,0
      - Stroke:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#60C0C0C0" Offset="0.0" /><GradientStop Color="#50303030" Offset="0.2" /><GradientStop Color="#70101010" Offset="0.5" /><GradientStop Color="#50303030" Offset="0.8" /><GradientStop Color="#60C0C0C0" Offset="1" /></LinearGradientBrush>
      - StrokeThickness=1
      - //
  - target: Windows.UI.Xaml.Shapes.Rectangle#HorizontalDecreaseRect
    styles:
      - Height=19
      - RadiusY=10
      - RadiusX=10
      - Margin=0,-12,-20,-10
      - Fill:=$ElementSysColor
  - target: Windows.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb
    styles:
      - Visibility=Visible
      - Height=26
      - Width=40
      - Margin=0,0,0,3
  - target: Windows.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb > Windows.UI.Xaml.Controls.Border
    styles:
      - CornerRadius=12
      - Background:=<WindhawkBlur BlurAmount="3" TintColor="#2A0F0F0F"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#A0D3D3D3" Offset="0.0" /><GradientStop Color="#60252525" Offset="0.28" /><GradientStop Color="#79101010" Offset="0.4" /><GradientStop Color="#79101010" Offset="0.6" /><GradientStop Color="#60252525" Offset="0.72" /><GradientStop Color="#A0C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - // The thumb on volume/brightness slider in action center
  - target: Windows.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb > Windows.UI.Xaml.Controls.Border > Windows.UI.Xaml.Shapes.Ellipse#SliderInnerThumb
    styles:
      - Visibility=1
      - // The default dot/knot inside the thumb of volume/brightness slider
  - target: Windows.UI.Xaml.Controls.Button[AutomationProperties.AutomationId=Microsoft.QuickAction.Volume]
    styles:
      - CornerRadius=18
  - target: ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Button#VolumeL2Button
    styles:
      - CornerRadius=19
      - // Controls the "Select a sound output" button
  - target: ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Button#VolumeL2Button > ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=19
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#49D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#50191919" Offset="0.4" /><GradientStop Color="#50191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#49C1C1C1" Offset="1" /></LinearGradientBrush>
      - // Controls Bg & border of the "Select a sound output" button
  - target: Windows.UI.Xaml.Controls.ListViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root
    styles:
      - CornerRadius=15
      - // Control the whitish highlight on output devices, spatial audio & project options in "Select a sound output" expanded section
  - target: Windows.UI.Xaml.Controls.Grid#FooterGrid
    styles:
      - Background=Transparent
      - BorderThickness=0
      - Margin=10,0,10,0
  - target: Windows.UI.Xaml.Controls.Grid[AutomationProperties.LocalizedLandmarkType=Footer]
    styles:
      - // Old target for bottom tray which contain battery status icon, settings icon for normal quick settings popup (win +A) at bottom & Wifi's expanded section's bottom where you can see "More Wifi Settings" or that Refresh wifi icon
  - target: Windows.UI.Xaml.Controls.Button#FooterButton[AutomationProperties.Name=Edit quick settings]
    styles:
      - Margin=0,0,8,0
      - CornerRadius=18
      - // No change visisble anywhere
  - target: Windows.UI.Xaml.Controls.Button[AutomationProperties.AutomationId=Microsoft.QuickAction.Battery]
    styles:
      - Margin=0
      - CornerRadius=18
      - // Battery Icon at bottom tray in action center
  - target: Windows.UI.Xaml.Controls.Button[AutomationProperties.AutomationId=Microsoft.QuickAction.Battery] > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=18
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#49D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#50191919" Offset="0.4" /><GradientStop Color="#50191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#49C1C1C1" Offset="1" /></LinearGradientBrush>
  - target: Windows.UI.Xaml.Controls.TextBlock#IconOutline
    styles:
      - FontSize=25
      - // The white outline of battery icon
  - target: Windows.UI.Xaml.Controls.TextBlock#IconFill
    styles:
      - FontSize=25
      - // The green or white filling of battery inside the battery icon
  - target: Windows.UI.Xaml.Controls.Button[AutomationProperties.AutomationId=Microsoft.QuickAction.Battery] > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter > Windows.UI.Xaml.Controls.StackPanel > Windows.UI.Xaml.Controls.Border > Windows.UI.Xaml.Controls.TextBlock
    styles:
      - FontSize=15
      - Margin=3,1,0,0
      - // Text beside battery icon
  - target: ItemsControl#RightFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button#FooterButton
    styles:
      - Margin:=0,0,3,0
      - CornerRadius=18
      - // Controls Setting buttonn at bottom tray in action center
  - target: ItemsControl#RightFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button#FooterButton > ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=18
      - Padding=0
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#49D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#50191919" Offset="0.4" /><GradientStop Color="#50191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#49C1C1C1" Offset="1" /></LinearGradientBrush>
      - // Controls Bg, border, etc of Setting button at bottom tray in action center
  - target: Microsoft.UI.Xaml.Controls.AnimatedIcon#FooterButtonIcon
    styles:
      - RenderTransform:=<ScaleTransform ScaleX="1.3" ScaleY="1.3" />
      - RenderTransformOrigin=0.5,0.5
      - // Worked for height & width of setting icon
  - target: QuickActions.ControlCenter.AccessibleWindow#PageWindow > ContentPresenter > Grid#FullScreenPageRoot
    styles:
      - Background:=Transparent
  - target: QuickActions.ControlCenter.AccessibleWindow#PageWindow > ContentPresenter > Grid#FullScreenPageRoot > ContentPresenter#PageHeader
    styles:
      - Background:=$overlay
      - CornerRadius=$CR2
      - Margin=7,7,7,7
  - target: Windows.UI.Xaml.Controls.ContentPresenter#PageHeader > Windows.UI.Xaml.Controls.Border
    styles:
      - Background=Transparent
      - BorderThickness=0
  - target: Windows.UI.Xaml.Controls.ContentPresenter#PageHeader
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#25D3D3D3" Offset="0" /><GradientStop Color="#12A0A0A0" Offset="0.07" /><GradientStop Color="#12707070" Offset="0.13" /><GradientStop Color="#00000000" Offset="0.7" /><GradientStop Color="#00000000" Offset="1" /></LinearGradientBrush>
      - // Makes the upper tray of expanded section of quick settings transparent
  - target: Windows.UI.Xaml.Controls.Button#BackButton
    styles:
      - CornerRadius=25
      - Margin=17,6,8,2
      - // back button that you press when you want to exit the expanded sections of each quick setting
  - target: Windows.UI.Xaml.Controls.Button#BackButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=25
      - RenderTransform:=<ScaleTransform ScaleX="0.95" ScaleY="0.93" />
      - RenderTransformOrigin=0.5,0.5
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#99D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#40101010" Offset="0.4" /><GradientStop Color="#40101010" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#99C1C1C1" Offset="1" /></LinearGradientBrush>
      - // Control bg & borders of "Windows.UI.Xaml.Controls.Button#BackButton"
  - target: ContentPresenter#PageContent > Grid > Grid > ItemsControl#LeftFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button
    styles:
      - Margin=15,0,0,0
      - CornerRadius=20
      - Padding=0
      - // "More Wi-Fi settings" button in Wifi's expanded section
  - target: ContentPresenter#PageContent > Grid > Grid > ItemsControl#LeftFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button > Grid#RootGrid
    styles:
      - CornerRadius=21
      - Padding=11,3,11,4
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#49D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#40101010" Offset="0.4" /><GradientStop Color="#40101010" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#49C1C1C1" Offset="1" /></LinearGradientBrush>
  - target: ContentPresenter#PageContent > Grid > Grid > ItemsControl#LeftFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button > Grid#RootGrid > ContentPresenter#Content > TextBlock
    styles:
      - FontSize=13
      - // "More Wi-Fi settings" text in Wifi's expanded section
  - target: ContentPresenter#PageContent > Grid > Grid > ItemsControl#RightFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button#FooterButton
    styles:
      - CornerRadius=18
      - Margin=0,0,10,0
      - Padding=0
      - // Speed test & Refresh buttons at bottom-right of Wi-Fi's expanded section
  - target: ContentPresenter#PageContent > Grid > Grid > ItemsControl#RightFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button#FooterButton > ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=18
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#49D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#50191919" Offset="0.4" /><GradientStop Color="#50191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#49C1C1C1" Offset="1" /></LinearGradientBrush>
      - // Bg & border for Speed test & Refresh buttons at bottom-right of Wi-Fi's expanded section
  - target: NetworkUX.View.ConnectedNetwork > StackPanel > StackPanel > Button#DisconnectButton
    styles:
      - CornerRadius=15.5
      - // "Disconnect" button on connected Wi-Fi network
  - target: NetworkUX.View.ConnectedNetwork > StackPanel > StackPanel > Button#DisconnectButton > ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=15.5
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#49D3D3D3" Offset="0.0" /><GradientStop Color="#60252525" Offset="0.28" /><GradientStop Color="#50191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#60252525" Offset="0.72" /><GradientStop Color="#49C1C1C1" Offset="1" /></LinearGradientBrush>
      - // Bg & border for "Disconnect" button on connected Wi-Fi network
  - target: ContentPresenter#PageContent > Grid > ItemsControl#Footer > ItemsPresenter > StackPanel > ContentPresenter > Border > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button
    styles:
      - Margin=15,3,0,0
      - CornerRadius=20
      - Padding=0
      - // "More Bluetooth/Accessibility/Project/Power settings" button in their expanded sections
  - target: ContentPresenter#PageContent > Grid > ItemsControl#Footer > ItemsPresenter > StackPanel > ContentPresenter > Border > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button > Grid#RootGrid
    styles:
      - CornerRadius=21
      - Padding=11,3,11,4
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="#40303030" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#49D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#50191919" Offset="0.4" /><GradientStop Color="#50191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#49C1C1C1" Offset="1" /></LinearGradientBrush>
      - // Bg, Border, etc for "More Bluetooth/Accessibility/Project/Power settings" button in their expanded sections
  - target: ContentPresenter#PageContent > Grid > ItemsControl#Footer > ItemsPresenter > StackPanel > ContentPresenter > Border > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button > Grid#RootGrid > ContentPresenter#Content > TextBlock
    styles:
      - FontSize=13
      - // "More Bluetooth/Accessibility/Project/Power settings" text in their expanded sections
  - target: ContentPresenter#PageContent
    styles:
      - Background:=Transparent
      - // Bottom layer that holds everything (except upper tray) inside expanded sections of all Wifi, Bluetooth, cast, accessibility, project, select a sound output; it's beneath "ContentPresenter#PageContent > Grid > Border",
  - target: ContentPresenter#PageContent > Grid > Border
    styles:
      - Background:=$ExpandedControlBG
      - CornerRadius=20
      - Margin=8,0,8,0
      - // The very inner top layer inside expanded wifi & bluetooth sections that holds content/names of wifis available & bluetooth devices available
  - target: ScrollViewer#ListContent
    styles:
      - Background:=$ExpandedControlBG
      - CornerRadius=20
      - Margin=8,0,8,0
      - // The very inner top layer inside expanded section of Accessibility that holds content/names of everything & every toggle
  - target: NetworkUX.View.SettingsListViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root
    styles:
      - CornerRadius=15
      - // Control the whitish highligght that appear on wifi options inside wifi's expanded section
  - target: DevicesFlowUI.View.NoKeyboardFocusListViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root
    styles:
      - CornerRadius=15
      - // Control the whitish highlight that appears on Bluetooth devices inside Bluetooth's expanded section, display elements in Project's expanded section
  - target: Windows.UI.Xaml.Shapes.Rectangle#OuterBorder
    styles:
      - RadiusX=8
      - RadiusY=8
      - Width:=45
      - Margin=0,0,20,0
      - // The outer border of the toggle that appears in expanded section of some quick settings like turning on/off of wifi/Bluetooth
  - target: Windows.UI.Xaml.Shapes.Rectangle#SwitchKnobOff
    styles:
      - RadiusY=8
      - RadiusX=8
      - Margin=0,0,0,0
      - // the knob that appears inside the same toggle when that quick setting is tunred off
  - target: Windows.UI.Xaml.Controls.Border#SwitchKnobOn
    styles:
      - CornerRadius=9
      - RenderTransform:=<TranslateTransform X="5" Y="0" />
      - // the knob that appears inside the same toggle when that quick setting is tunred on
  - target: Windows.UI.Xaml.Shapes.Rectangle#SwitchKnobBounds
    styles:
      - RadiusX=10
      - RadiusY=10
      - Height=20
      - Margin=0,0,20,0
      - Width:=45
      - Fill:=$ElementSysColor
      - // the actual background for the toggle
  - target: ControlCenter.MediaTransportControls
    styles:
      - VerticalAlignment=0
      - Grid.Row=0
      - Canvas.ZIndex=1
  - target: Windows.UI.Xaml.Controls.Grid#MediaTransportControlsRegion
    styles:
      - Height={{ max(155, min(300, MediaHyt * 0.8)) }}
      - ActualHeight=>MediaHyt
      - CornerRadius=50
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#200F0F0F" TintSaturation="1.25" />
      - Margin=0,0,0,11
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50D3D3D3" Offset="0.0" /><GradientStop Color="#40303030" Offset="0.1" /><GradientStop Color="#40303030" Offset="0.9" /><GradientStop Color="#50D3D3D3" Offset="1" /></LinearGradientBrush>
      - Grid.Row=0
      - VerticalAlignment=Top
      - // Main layer behind media control popup
  - target: Grid#MediaTransportControlsRoot
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#25D3D3D3" Offset="0" /><GradientStop Color="#12A0A0A0" Offset="0.025" /><GradientStop Color="#12707070" Offset="0.05" /><GradientStop Color="#05505050" Offset="0.08" /><GradientStop Color="#00000000" Offset="0.14" /><GradientStop Color="#00000000" Offset="0.85" /><GradientStop Color="#12707070" Offset="0.95" /><GradientStop Color="#12AAAAAA" Offset="0.975" /><GradientStop Color="#25C5C5C5" Offset="1" /></LinearGradientBrush>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#50D3D3D3" Offset="0.0" /><GradientStop Color="#50D3D3D3" Offset="0.05" /><GradientStop Color="#1F303030" Offset="0.25" /><GradientStop Color="#30303030" Offset="0.7" /><GradientStop Color="#653A3A3A" Offset="0.8" /><GradientStop Color="#595A5A5A" Offset="1" /></LinearGradientBrush>
      - BorderThickness=0
      - CornerRadius=50
      - // Whitish layer in media controls popup
  - target: Windows.UI.Xaml.Controls.Grid#ThumbnailImage
    styles:
      - Visibility=0
      - Margin=2,-5,1,0
      - RenderTransform:=<ScaleTransform ScaleX="1.3" ScaleY="1.3" />
      - RenderTransformOrigin=0.5,0.5
      - Padding=2,0,0,0
      - // Thumbnail of media playing inside media control popup
  - target: Windows.UI.Xaml.Controls.TextBlock#AppNameText
    styles:
      - FontSize=14
      - // Size of app name in media controls popup
  - target: Windows.UI.Xaml.Controls.Image#IconImage
    styles:
      - Height=24
      - Width=24
      - // Height & width of app icon in media controls popup
  - target: ContentPresenter#Content > StackPanel > TextBlock#TitleText
    styles:
      - FontSize=13
  - target: ContentPresenter#Content > StackPanel > TextBlock#StatusText
    styles:
      - FontSize=13
  - target: Windows.UI.Xaml.Controls.StackPanel#PrimaryAndSecondaryTextContainer
    styles:
      - VerticalAlignment=Center
      - HorizontalAlignment=Left
      - Padding=13,6,12,7.5
      - CornerRadius=25
      - BorderBrush:=<LinearGradientBrush StartPoint="0.485,0" EndPoint="0.515,1"><GradientStop Color="#50D3D3D3" Offset="0.0" /><GradientStop Color="#50303030" Offset="0.3" /><GradientStop Color="#50303030" Offset="0.5" /><GradientStop Color="#50303030" Offset="0.7" /><GradientStop Color="#50D3D3D3" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1.2,1,1.2,1
      - Background:=<WindhawkBlur BlurAmount="16" TintColor="#30707070"/>
      - Margin=-10,-5,2,0
      - // Container holding the Titles & Channel name of the media playing in the media controls popup
  - target: Windows.UI.Xaml.Controls.Primitives.RepeatButton#PreviousButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Foreground:=$TurnedOnBg
      - Background:=Transparent
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#59505050" Offset="0.15" /><GradientStop Color="#50404040" Offset="0.28" /><GradientStop Color="#50202020" Offset="0.5" /><GradientStop Color="#50404040" Offset="0.72" /><GradientStop Color="#50595959" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=10
      - Canvas.ZIndex=10
      - RenderTransform:=<ScaleTransform ScaleX="1.15" ScaleY="1.2" />
      - RenderTransformOrigin=0.5,0.5
      - // Previous button in media controls
  - target: Windows.UI.Xaml.Controls.Button#PlayPauseButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Foreground:=$TurnedOnBg
      - Background:=Transparent
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#59505050" Offset="0.15" /><GradientStop Color="#50404040" Offset="0.28" /><GradientStop Color="#50202020" Offset="0.5" /><GradientStop Color="#50404040" Offset="0.72" /><GradientStop Color="#50595959" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=10
      - Canvas.ZIndex=10
      - RenderTransform:=<ScaleTransform ScaleX="1.15" ScaleY="1.2" />
      - RenderTransformOrigin=0.5,0.5
      - // Play & Pause button in media controls
  - target: Windows.UI.Xaml.Controls.Primitives.RepeatButton#NextButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Foreground:=$TurnedOnBg
      - Background:=Transparent
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#59505050" Offset="0.15" /><GradientStop Color="#50404040" Offset="0.28" /><GradientStop Color="#50202020" Offset="0.5" /><GradientStop Color="#50404040" Offset="0.72" /><GradientStop Color="#50595959" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - CornerRadius=10
      - Canvas.ZIndex=10
      - RenderTransform:=<ScaleTransform ScaleX="1.15" ScaleY="1.2" />
      - RenderTransformOrigin=0.5,0.5
      - // Next button in media controls
  - target: Grid#ToastPeekRegion
    styles:
      - Background=Transparent
      - Grid.Column=0
      - Grid.Row=2
  - target: ActionCenter.FlexibleToastView#FlexibleNormalToastView
    styles:
      - Background:=Transparent
  - target: Windows.UI.Xaml.Controls.Border#ToastBackgroundBorder
    styles:
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#60404040" Offset="0.15" /><GradientStop Color="#55404040" Offset="0.28" /><GradientStop Color="#65252525" Offset="0.5" /><GradientStop Color="#55404040" Offset="0.72" /><GradientStop Color="#60404040" Offset="0.85" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - CornerRadius=40
      - Margin=-1,0,-1,0
      - Background:=<WindhawkBlur BlurAmount="5" TintColor="#100F0F0F" TintSaturation="1.3" />
  - target: Border#ToastBackgroundBorder2
    styles:
      - Background:=$Glass
      - BorderThickness=1
      - CornerRadius=30
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#50696969" Offset="0.5" /><GradientStop Color="#653C3C3C" Offset="1" /></LinearGradientBrush>
  - target: Windows.UI.Xaml.Controls.Border#ToastBorder
    styles:
      - BorderThickness=10
  - target: Border#JumpListRestyledAcrylic
    styles:
      - Background:=$GlassDark
      - BorderThickness=0.4,1,0.4,0.3
      - CornerRadius=33
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#70404040" Offset="0.2" /><GradientStop Color="#70101010" Offset="0.5" /><GradientStop Color="#70404040" Offset="0.8" /><GradientStop Color="#70D3D3D3" Offset="1" /></LinearGradientBrush>
      - Margin=-7,-3,-5,-5
  - target: JumpViewUI.SystemItemListViewItem > Grid#LayoutRoot, JumpViewUI.JumpListListViewItem > Grid#LayoutRoot, JumpViewUI.JumpListCategoryHeaderControl > Grid
    styles:
      - Transitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="False" FromHorizontalOffset="-30" FromVerticalOffset="20" /></TransitionCollection>
  - target: JumpViewUI.SystemItemListViewItem > Grid#LayoutRoot > Border#BackgroundBorder
    styles:
      - CornerRadius=12
      - // One of the targets for a few of the whitish highlights that appears when you hover over anything (from taskbar apps) inside jump list popup
  - target: JumpViewUI.JumpListListViewItem > Grid#LayoutRoot > Border#BackgroundBorder
    styles:
      - CornerRadius=12
      - // Another one of the targets for a few of the whitish highlights that appears when you hover over anything (from taskbar apps) inside jump list popup
  - target: MenuFlyoutPresenter
    styles:
      - CornerRadius={{MenuHyt==``?23:MenuHyt>200?max(35,min(45,MenuHyt*0.1)):MenuHyt>=80?max(32.5,min(42.5,MenuHyt*0.1625)):max(23,min(26,MenuHyt*0.2875))}}
  - target: Windows.UI.Xaml.Controls.MenuFlyoutPresenter > Windows.UI.Xaml.Controls.Border
    styles:
      - ActualHeight=>MenuHyt
      - Background:=$GlassDark
      - BorderThickness=$BorderThickness
      - CornerRadius={{MenuHyt==``?23:MenuHyt>200?max(35,min(45,MenuHyt*0.1)):MenuHyt>=80?max(32.5,min(42.5,MenuHyt*0.1625)):max(23,min(26,MenuHyt*0.2875))}}
      - Padding=4,4,4,4
      - BorderBrush:=$BorderBrush
  - target: Windows.UI.Xaml.Controls.MenuFlyoutItem, Windows.UI.Xaml.Controls.ToggleMenuFlyoutItem, Windows.UI.Xaml.Controls.MenuFlyoutSubItem
    styles:
      - CornerRadius=15
  - target: ActionCenter.SeeMoreLessView#SeeMoreLessViewInstance > Button#SeeMoreLessButton > ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=10
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="#80303030" TintSaturation="1.5" />
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#79D3D3D3" Offset="0.0" /><GradientStop Color="#50252525" Offset="0.28" /><GradientStop Color="#60191919" Offset="0.4" /><GradientStop Color="#60191919" Offset="0.6" /><GradientStop Color="#50252525" Offset="0.72" /><GradientStop Color="#79C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness:=1
  - target: ActionCenter.NotificationListViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter > ActionCenter.FlexibleItemView > Grid#MainGrid > Grid#ItemGrid > ActionCenter.NotificationContentView#NotificationContentView > Grid#ContentGrid > Grid#TitleGrid > ActionCenter.ExpandButtonView#ExpandButtonView
    styles:
      - // Leftover
  - target: Windows.UI.Xaml.Controls.ToolTip > Windows.UI.Xaml.Controls.ContentPresenter#LayoutRoot
    styles:
      - Background:=$GlassDark
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="#70D3D3D3" Offset="0.0" /><GradientStop Color="#59606060" Offset="0.17" /><GradientStop Color="#50393939" Offset="0.27" /><GradientStop Color="#60202020" Offset="0.5" /><GradientStop Color="#50393939" Offset="0.71" /><GradientStop Color="#50606060" Offset="0.83" /><GradientStop Color="#70C1C1C1" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - Padding={{ max(14, min(18.5, TooltipHeight * 0.25)) }},{{ max(8, min(12, TooltipHeight * 0.2)) }},{{ max(14, min(17, TooltipHeight * 0.25)) }},{{ max(9, min(12, TooltipHeight * 0.22)) }}
      - FontSize=14
      - CornerRadius={{ max(19, min(67, (TooltipHeight / 2.1) * 1)) }}
      - ActualHeight=>TooltipHeight
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="0" FromVerticalOffset="20" /></TransitionCollection>
  - target: SharePickerUI.SharePicker
    styles:
      - Background:=Transparent
  - target: SharePickerUI.SharePicker > Windows.UI.Xaml.Controls.Grid#RootGrid
    styles:
      - Background:=$GlassDark
      - BorderThickness=$BorderThickness
      - BorderBrush:=$BorderBrush
      - Margin=0
      - Padding=0
      - VerticalAlignment=Stretch
      - HorizontalAlignment=Stretch
  - target: Windows.UI.Xaml.Controls.Grid#SharePickerHeaderL1
    styles:
      - Margin=12,12,12,0
  - target: SharePickerUI.MeControl > Windows.UI.Xaml.Controls.Button#MeControlImage
    styles:
      - CornerRadius=30
      - Margin=0,0,8,0
  - target: Windows.UI.Xaml.Controls.Button#SharePickerCloseButton
    styles:
      - CornerRadius=25
      - Margin=0,0,10,0
  - target: Windows.UI.Xaml.Controls.Button#SharePickerCloseButton@CommonStates > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - Background@PointerOver:=$TurnedOffBg
      - Background@Pressed:=$ExpandedControlBG
  - target: Windows.UI.Xaml.Controls.StackPanel#PreviewComponentPanel
    styles:
      - Background:=$GlassDarkBottomTray
      - CornerRadius=40
      - Margin=12,8,12,8
      - BorderThickness=1
      - BorderBrush:=$ElementBorderBrush
      - Padding=10
      - // Bg of object preview, which is being shared
  - target: Windows.UI.Xaml.Controls.Grid#LinkPreview > Windows.UI.Xaml.Controls.Border#PreviewImageGrid
    styles:
      - CornerRadius=14
      - BorderThickness=0.5
      - BorderBrush:=$ElementBorderBrush
  - target: Windows.UI.Xaml.Controls.Grid#ThumbnailPreviewWithoutCompress > Windows.UI.Xaml.Controls.Border#PreviewThumbnailSingleAttachment
    styles:
      - CornerRadius=14
      - BorderThickness=0.5
      - BorderBrush:=$ElementBorderBrush
  - target: Windows.UI.Xaml.Controls.Button#CopyLinkButton
    styles:
      - CornerRadius=3
      - Background:=$TurnedOffBg
  - target: Windows.UI.Xaml.Controls.Button#CopyLinkButton@CommonStates > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - Background@PointerOver:=$ElementBG
      - Background@Pressed:=$TurnedOnBg
  - target: Windows.UI.Xaml.Controls.Button#QRCodeButton
    styles:
      - CornerRadius=14
      - Background:=$TurnedOffBg
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.2" />
      - RenderTransformOrigin=0.5,0.5
      - Margin=0,0,30,0
  - target: Windows.UI.Xaml.Controls.Button#CopyFileButton
    styles:
      - CornerRadius=$CR3
      - Background:=$TurnedOffBg
  - target: Windows.UI.Xaml.Controls.Grid#ShareToPeopleContactsGrid
    styles:
      - Background:=$ExpandedControlBG
      - CornerRadius=30
      - BorderThickness=1
      - BorderBrush:=$ElementBorderBrush
      - Margin=12,10,0,8
  - target: SharePickerUI.PeopleContactItem > Windows.UI.Xaml.Controls.Grid
    styles:
      - CornerRadius=16
      - Background:=Transparent
  - target: SharePickerUI.PeopleContactItem@CommonStates > Windows.UI.Xaml.Controls.Grid
    styles:
      - Background@PointerOver:=$TurnedOffBg
      - Background@Pressed:=$GlassDarkBottomTray
  - target: SharePickerUI.BadgedPersonPicture > Windows.UI.Xaml.Controls.Grid#RootGrid > Windows.UI.Xaml.Controls.Grid#BadgeGrid > Windows.UI.Xaml.Shapes.Ellipse#BadgingBackgroundEllipse
    styles:
      - Fill:=Transparent
  - target: SharePickerUI.ShareToApps > Windows.UI.Xaml.Controls.Grid#RootGrid
    styles:
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="#4C1E1E1E"/>
      - CornerRadius=30
      - Margin=12,10,12,8
      - BorderThickness=1
      - BorderBrush:=$ElementBorderBrush
      - Padding=10,15,10,10
  - target: SharePickerUI.ShareItem
    styles:
      - CornerRadius=16
      - Margin=4
  - target: SharePickerUI.ShareItem@CommonStates > Windows.UI.Xaml.Controls.Grid#RegularGrid
    styles:
      - Background@PointerOver:=$TurnedOffBg
      - Background@Pressed:=$GlassDarkBottomTray
      - CornerRadius=16
  - target: TileControl.TileCustomControl > Windows.UI.Xaml.Controls.Grid
    styles:
      - CornerRadius=16
  - target: SharePickerUI.ShareToDevicesSection > Windows.UI.Xaml.Controls.Grid > SharePickerUI.ShareToDevices > Windows.UI.Xaml.Controls.Grid
    styles:
      - Background:=$ExpandedControlBG
      - CornerRadius=20
      - Margin=12,0,12,8
      - BorderThickness=0.5
      - BorderBrush:=$ElementBorderBrush
      - Padding=8
  - target: Windows.UI.Xaml.Controls.Button#TurnOnNearbyShare
    styles:
      - CornerRadius=$CR3
      - Background:=$ElementSysColor
  - target: Windows.UI.Xaml.Shapes.Rectangle#LineSeparator
    styles:
      - Visibility=Collapsed
  - target: Windows.UI.Xaml.Shapes.Rectangle#AppSectionLineSeparator
    styles:
      - Visibility=Collapsed
  - target: Windows.UI.Xaml.Controls.Border#ScrollBarSeparator
    styles:
      - Visibility=Collapsed
```
</details>
