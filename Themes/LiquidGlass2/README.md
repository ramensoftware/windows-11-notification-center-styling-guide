# LiquidGlass theme for Windows 11 Notification Center Styler

**Author**: [MohsinHasan](https://github.com/mohsinhasanpc)

> [!NOTE]
> Windows version theme is based on: 26300.10075,
> might cause some issues on older versions.

## Notification Center

![Control Center](screenshotcontrolcenter.png)
![Redesigned Media Player](screenshotRedesignedMediaPlayer.png)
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
  - BorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource FlyoutBorderEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.25" /><GradientStop Color="{ThemeResource FlyoutBorderEdge}" Offset="1" /></LinearGradientBrush>
  - overlay=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.2" />
  - CR3=12
  - BorderThickness=0.3,1,0.3,1
  - ElementBG=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.5" />
  - ElementBorderBrush=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource FlyoutBorderEdge}" Offset="1" /><GradientStop Color="{ThemeResource ElementBorderMid}" Offset="0.15" /></LinearGradientBrush>
  - ElementBorderThickness=0.3,0.5,0.3,1
  - ElementSysColor=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="1" />
  - GlassDark=<WindhawkBlur BlurAmount="5" TintColor="{ThemeResource MainGlassBg}" TintSaturation="1.5" TintLuminosityOpacity="0.1" />
  - ControlCenterGlass=<WindhawkBlur BlurAmount="5" TintColor="{ThemeResource ControlCenterGlassBg}" TintSaturation="1.5" TintLuminosityOpacity="0.15" />
  - GlassDarkBottomTray=<WindhawkBlur BlurAmount="11" TintColor="{ThemeResource TrayGlassBg}" TintSaturation="1.5" />
  - L2HeaderGlass=<WindhawkBlur BlurAmount="3" TintColor="{ThemeResource TrayGlassBg}" TintSaturation="1.5" />
  - ExpandedControlBG=<WindhawkBlur BlurAmount="1" TintColor="{ThemeResource ExpandedSectionBg}" />
  - TurnedOnBg=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="1" />
  - TurnedOffBg=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource ToggleOffBg}" TintSaturation="1.5" />
  - ActionCenterButton=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource ActionCenterButtonBg}" TintSaturation="1.5" />
  - ToastButton=<WindhawkBlur BlurAmount="11" TintColor="{ThemeResource ToastButtonBg}" TintSaturation="1.5" />
  - NotificationCardButton=<WindhawkBlur BlurAmount="11" TintColor="{ThemeResource NotificationCardButtonBg}" TintSaturation="1.5" />
  - PillButton=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource PillButtonBg}" TintSaturation="1.5" />
  - PillButtonBorder=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderBrightEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.35" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.65" /><GradientStop Color="{ThemeResource ButtonBorderBrightEdge}" Offset="1" /></LinearGradientBrush>
  - GlassButtonBorder=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.28" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.4" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.6" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.72" /><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="1" /></LinearGradientBrush>
  - SoftButtonBorder=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.28" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.4" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.6" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.72" /><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="1" /></LinearGradientBrush>
  - // Dynamic Media Player layout metrics anchored to MediaTransportControlsRegion ActualWidth (MediaCardW)
  - MediaW=(MediaCardW==``?360:MediaCardW)
  - MediaH=(max(162,min(210,$MediaW*0.478)))
  - MediaCardRadius=(max(35,min(45,$MediaH*0.25)))
  - MediaArtSize=(max(122,min(168,$MediaW*0.372)))
  - MediaArtRadius=(max(16,min(26,$MediaCardRadius-14)))
  - MediaArtLeft=(max(-12,min(4,(($MediaH-$MediaArtSize)*0.5)-26)))
  - MediaRightColX=(MediaArtW==0?0:$MediaArtLeft+$MediaArtSize+max(12,min(18,$MediaW*0.039)))
  - MediaRightEdge=(max(-20,min(-10,-($MediaW*0.039))))
  - MediaAppTop=(max(4,min(10,$MediaH*0.035)))
  - MediaTextTop=(max(24,min(36,$MediaH*0.163)))
  - MediaPillBottom=(max(-8,min(-2,-($MediaH*0.023))))
  - MediaSideBtn=(max(34,min(46,$MediaW*0.1055)))
  - MediaPlayBtn=(max(38,min(52,$MediaW*0.1167)))
  - MediaPillSpacing=(max(6,min(12,$MediaW*0.022)))
  - MediaPillPadX=(max(6,min(12,$MediaW*0.022)))
  - MediaPillPadY=(max(3,min(6,$MediaH*0.023)))
  - MediaPillRadius=(MediaPillH==``?26:max(23,min(33,MediaPillH*0.55)))
controlStyles:
  - target: Grid#LayoutRoot
    styles:
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: Border#BackgroundBorder
    styles:
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.083" />
  - target: MenuFlyoutPresenter > Border
    styles:
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="30" FromVerticalOffset="-40" /></TransitionCollection>
      - // Right-click / "..." flyout animation
  - target: ScrollViewer#MenuFlyoutPresenterScrollViewer > Border > Grid > ScrollContentPresenter > ItemsPresenter > StackPanel
    styles:
      - ChildrenTransitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="False" FromHorizontalOffset="-30" FromVerticalOffset="20" /></TransitionCollection>
      - // Menu item entrance animation inside right-click / "..." flyouts
  - target: ActionCenter.NotificationListView#MainListView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel
    styles:
      - AreStickyGroupHeadersEnabled=False
      - Margin=0,{{DndTextVisibility==0?0:TopBannerH==``?68:max(58,min(95,TopBannerH+18))}},0,12
      - ChildrenTransitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="True" FromHorizontalOffset="28" FromVerticalOffset="0" /><AddDeleteThemeTransition /><RepositionThemeTransition /></TransitionCollection>
      - // Smoothly shifts remaining notifications and offsets initial items below the floating top banner
  - target: Windows.UI.Xaml.Controls.ContentPresenter
    styles:
      - BorderThickness=0
      - // Important to not break things in Control Center
  - target: Windows.UI.Xaml.Controls.Control > Windows.UI.Xaml.Controls.Border
    styles:
      - CornerRadius=20
  - target: Windows.UI.Xaml.Controls.ContentPresenter > Windows.UI.Xaml.Controls.Border, Border#WADFeatureFooter
    styles:
      - BorderThickness=0
      - Background=Transparent
      - // Bottom tray for expanded sections of "Bluetooth", "Accessibility", "Project" & "Select a sound output"
  - target: ActionCenter.NotificationListView#MainListView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter
    styles:
      - Margin=1,0,2,0
      - // Inside content of notification panel
  - target: ScrollViewer#CalendarControlScrollViewer > Border > Grid > ScrollContentPresenter#ScrollContentPresenter
    styles:
      - Margin=1,0,2,0
      - // Inside content of calendar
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
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.2" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.5" /><GradientStop Color="{ThemeResource OuterPanelBorderBottom}" Offset="0.8" /><GradientStop Color="{ThemeResource OuterPanelBorderBottom}" Offset="1" /></LinearGradientBrush>
  - target: Grid#NotificationCenterTopBanner
    styles:
      - Background:=$GlassDarkBottomTray
      - CornerRadius=24
      - Margin=10,10,10,5
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.2" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.5" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.8" /><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1.2,1,1.2,1
      - ActualHeight=>TopBannerH
      - Canvas.ZIndex=10
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
      - // Top "Notification" heading at very top of notification panel
  - target: ActionCenter.NotificationCenterView#NotificationCenterView
    styles:
      - Grid.Row={{DndTextVisibility==0?2:0}}
      - Grid.RowSpan={{DndTextVisibility==0?1:3}}
      - Canvas.ZIndex=-1
      - // Extends NotificationCenterView behind the floating top banner pill inside NotificationCenterGrid
      - // Keeps it below the "Do not disturb is on" text when the text is shown
  - target: Grid#DoNotDisturbSubtext
    styles:
      - Visibility=>DndTextVisibility
      - // "Do not disturb is on" text under the top banner (0 = shown, 1 = hidden)
  - target: Button#ClearAll
    styles:
      - AccessKey=x
      - CornerRadius=13
      - // "Clear All" button at top of notification panel
  - target: Button#ClearAll > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Background@Normal:=$PillButton
      - Background@PointerOver:=<WindhawkBlur BlurAmount="0" TintColor="#A5C42B1C" TintSaturation="1.5" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="0" TintColor="#D09A1B12" TintSaturation="1.5" />
      - Background@Disabled:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource ClearAllDisabledBg}" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=$PillButtonBorder
      - CornerRadius=13
      - Margin=5
      - Padding=7,2,7,3
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.15" ScaleY="1.15" />
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1.15" ScaleY="1.15" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.2" ScaleY="1.22" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.1" ScaleY="1.1" />
      - // Controls Bg, border, etc of "Clear All" button at top of notification panel
  - target: Windows.UI.Xaml.Controls.Primitives.ToggleButton#DoNotDisturbButton
    styles:
      - CornerRadius=13
      - // "DND" button at Top of Notification Panel
  - target: Windows.UI.Xaml.Controls.Primitives.ToggleButton#DoNotDisturbButton > Windows.UI.Xaml.Controls.Grid@CommonStates > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - Background@Normal:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource DndButtonNormalBg}" TintSaturation="1.5" />
      - Background@PointerOver:=$PillButton
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.18" />
      - Background@Disabled:=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.12" />
      - Background@Checked:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.9" />
      - Background@CheckedPointerOver:=<SolidColorBrush Color="{ThemeResource AccentColorHover}" Opacity="1" />
      - Background@CheckedPressed:=<SolidColorBrush Color="{ThemeResource AccentColorPressed}" Opacity="0.9" />
      - Background@CheckedDisabled:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.5" />
      - BorderThickness=1
      - BorderBrush:=$PillButtonBorder
      - CornerRadius=13
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.18" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.22" ScaleY="1.2" />
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1.22" ScaleY="1.2" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.28" ScaleY="1.26" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.11" ScaleY="1.1" />
      - RenderTransform@Checked:=<ScaleTransform ScaleX="1.22" ScaleY="1.2" />
      - RenderTransform@CheckedPointerOver:=<ScaleTransform ScaleX="1.28" ScaleY="1.26" />
      - RenderTransform@CheckedPressed:=<ScaleTransform ScaleX="1.11" ScaleY="1.1" />
      - // Controls Bg, border, etc of "DND" button at Top of Notification Panel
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
  - target: ActionCenter.NotificationListViewHeaderItem
    styles:
      - Margin=25,6,25,2
      - CornerRadius=18
      - Height=35
      - // Control the height & width of the app name/heading of notifications inside notification panel
  - target: Windows.UI.Xaml.Controls.Grid#RootGrid > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - Background:=<WindhawkBlur BlurAmount="13" TintColor="{ThemeResource NotificationGroupHeaderBg}" />
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource ElementBorderMid}" Offset="0.4" /><GradientStop Color="{ThemeResource ElementBorderMid}" Offset="0.65" /><GradientStop Color="{ThemeResource OuterPanelBorderBottom}" Offset="1" /></LinearGradientBrush>
      - CornerRadius=18
      - // Controls the background of the app name of notifications in notification panel
  - target: Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border#ItemOpaquePlating
    styles:
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource NotificationCardBg}" />
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource ElementBorderMid}" Offset="0.35" /><GradientStop Color="{ThemeResource ElementBorderMid}" Offset="0.65" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="1" /></LinearGradientBrush>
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
  - target: Windows.UI.Xaml.Controls.Button#SettingsButton > Windows.UI.Xaml.Controls.Grid@CommonStates > Windows.UI.Xaml.Controls.Border#Border
    styles:
      - CornerRadius=15
      - Margin=0
      - Background:=$ToastButton
      - BorderThickness=1
      - BorderBrush:=$GlassButtonBorder
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.14" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.12" ScaleY="1.1" />
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1.12" ScaleY="1.1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.18" ScaleY="1.16" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.07" ScaleY="1.06" />
  - target: Windows.UI.Xaml.Controls.Button#DismissButton
    styles:
      - CornerRadius=15
      - Margin=0,0,10,0
      - // Dismiss (X) button on toast notification popups
  - target: Windows.UI.Xaml.Controls.Button#DismissButton > Windows.UI.Xaml.Controls.Grid@CommonStates > Windows.UI.Xaml.Controls.Border#Border
    styles:
      - CornerRadius=15
      - Margin=0
      - Background:=$ToastButton
      - Background@PointerOver:=<WindhawkBlur BlurAmount="11" TintColor="#A5C42B1C" TintSaturation="1.5" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="11" TintColor="#D09A1B12" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=$GlassButtonBorder
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.14" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.12" ScaleY="1.1" />
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1.12" ScaleY="1.1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.25" ScaleY="1.23" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.07" ScaleY="1.06" />
  - target: Grid#TitleGrid > Windows.UI.Xaml.Controls.Button#SettingsButton
    styles:
      - CornerRadius=15
      - Margin=0,10,4,0
      - // Three dots (...) button on notification cards inside Win+N
  - target: Grid#TitleGrid > Windows.UI.Xaml.Controls.Button#SettingsButton > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border#Border
    styles:
      - CornerRadius=15
      - Margin=0
      - Background:=$NotificationCardButton
      - BorderThickness=1
      - BorderBrush:=$GlassButtonBorder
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
      - Background:=$NotificationCardButton
      - Background@PointerOver:=<WindhawkBlur BlurAmount="11" TintColor="#B5C42B1C" TintSaturation="1.5" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="11" TintColor="#D09A1B12" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=$GlassButtonBorder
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
      - Background:=$ToastButton
      - BorderThickness=1
      - BorderBrush:=$GlassButtonBorder
      - RenderTransform:=<ScaleTransform ScaleX="0.85" ScaleY="0.9" />
      - RenderTransformOrigin=0.5,0.5
  - target: Grid#GroupGrid > Windows.UI.Xaml.Controls.Button#DismissButton
    styles:
      - CornerRadius=15
      - Margin=-10,0,10,0
      - // Dismiss (X) button inside app group header pill
  - target: Grid#GroupGrid > Windows.UI.Xaml.Controls.Button#DismissButton > Windows.UI.Xaml.Controls.Grid@CommonStates > Windows.UI.Xaml.Controls.Border#Border
    styles:
      - CornerRadius=15
      - Margin=0
      - Background:=$ToastButton
      - Background@PointerOver:=<WindhawkBlur BlurAmount="11" TintColor="#B5C42B1C" TintSaturation="1.5" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="11" TintColor="#D09A1B12" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=$GlassButtonBorder
      - RenderTransform:=<ScaleTransform ScaleX="0.85" ScaleY="0.9" />
      - RenderTransformOrigin=0.5,0.5
  - target: ActionCenter.GroupTitleView#GroupTitle > Grid#GroupTitleGrid > TextBlock#Title
    styles:
      - MaxWidth=140
      - // App name in the app group header pill, short enough to leave room for its buttons
  - target: Windows.UI.Xaml.Controls.Border#FocusVisual
    styles:
      - CornerRadius=15
  - target: Grid#GroupGrid > Windows.UI.Xaml.Controls.Button > Windows.UI.Xaml.Controls.Grid > Windows.UI.Xaml.Controls.Border > Windows.UI.Xaml.Controls.Border#FocusVisual
    styles:
      - Margin=-1
      - // Keeps the focus ring of the buttons inside the app group header pill
  - target: ScrollViewer > ScrollContentPresenter > Border > Frame > ContentPresenter > ActionCenter.NotificationCenterPage > Grid#RootGrid > Grid#RootContent > Grid#NotificationCenterGrid > ActionCenter.NotificationCenterView#NotificationCenterView > Grid#MainGrid > ActionCenter.NotificationListView#MainListView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > ActionCenter.NotificationListViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter > ActionCenter.FlexibleItemView > Grid#MainGrid > Grid#ItemGrid > ActionCenter.NotificationContentView#NotificationContentView > Grid#ContentGrid > Grid#TitleGrid > ActionCenter.ExpandButtonView#ExpandButtonView > Button#ExpandButton > Grid > Border#Border > ContentPresenter#ContentPresenter > StackPanel
    styles:
      - Margin=10,1,0,0
  - target: Button#VerbButton
    styles:
      - ActualHeight=>VerbHyt
  - target: Button#VerbButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius={{ max(17, min(34, VerbHyt * 0.5)) }}
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource AccentColor}" TintOpacity="0.5" />
      - Background@PointerOver:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource AccentColor}" TintOpacity="0.65" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource AccentColor}" TintOpacity="0.7" />
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.3" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.7" /><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - MinHeight=40
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
  - target: ActionCenter.MultiLineTextBox#Edit
    styles:
      - CornerRadius=16
      - // "Type a reply" text box inside notifications
  - target: ActionCenter.MultiLineTextBox#Edit > Grid@CommonStates > Border#BorderElement
    styles:
      - CornerRadius=16
      - Background@Normal:=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource ReplyBoxBg}" TintSaturation="1.5" />
      - Background@PointerOver:=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource ReplyBoxBgHover}" TintSaturation="1.5" />
      - Background@Focused:=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource ReplyBoxBgFocused}" TintSaturation="1.5" />
      - Background@Disabled:=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource ReplyBoxBgDisabled}" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush@Normal:=$SoftButtonBorder
      - BorderBrush@PointerOver:=$GlassButtonBorder
      - BorderBrush@Focused:=$PillButtonBorder
      - // Bg & border of "Type a reply" box inside notifications
  - target: ActionCenter.EditView > Grid#MainGrid > Button#BuddyButton
    styles:
      - ActualHeight=>BuddyHyt
      - // "Send" button next to "Type a reply" box inside notifications
  - target: ActionCenter.EditView > Grid#MainGrid > Button#BuddyButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius={{ max(14, min(30, BuddyHyt * 0.5)) }}
      - Background@Normal:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource AccentColor}" TintOpacity="0.5"/>
      - Background@PointerOver:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource AccentColor}" TintOpacity="0.65"/>
      - Background@Pressed:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource AccentColor}" TintOpacity="0.7"/>
      - Background@Disabled:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource ClearAllDisabledBg}" TintSaturation="1.5"/>
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.3" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.7" /><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.4
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
      - // Bg, border, etc of "Send" button
  - target: Grid#CalendarCenterGrid
    styles:
      - Background:=$GlassDark
      - BorderThickness=1,1,1,1
      - CornerRadius=30
      - Margin=0,5,0,5
      - MinHeight=60
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.2" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.5" /><GradientStop Color="{ThemeResource OuterPanelBorderBottom}" Offset="0.8" /><GradientStop Color="{ThemeResource OuterPanelBorderBottom}" Offset="1" /></LinearGradientBrush>
  - target: ScrollViewer#CalendarControlScrollViewer
    styles:
      - Background:=$ElementBG
      - CornerRadius=30
      - Margin=-10,11,-10,-14
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource ElementBorderMid}" Offset="0.5" /><GradientStop Color="{ThemeResource OuterPanelBorderBottom}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=0.3,0.5,0.3,0.5
  - target: Border#CalendarHeaderMinimizedOverlay
    styles:
      - Background:=$GlassDarkBottomTray
      - CornerRadius=21
      - Margin=-9,-5,-9,-4
      - Height=45
      - BorderBrush:=$SoftButtonBorder
      - BorderThickness=1
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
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
      - Background:=$PillButton
      - BorderThickness=1
      - BorderBrush:=$PillButtonBorder
      - CornerRadius=13
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.15" />
      - RenderTransformOrigin=0.5,0.5
      - // Expand or collapse button in notification panel's bottom tray for expansion/collapse of full calender
  - target: CalendarView#CalendarControl > Border > Grid > Grid > Button#HeaderButton > ContentPresenter#Text@CommonStates  
    styles:
      - CornerRadius=15
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.14" />
      - RenderTransformOrigin=0.25,0.75
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.04" ScaleY="1.04" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.96" ScaleY="0.96" />
      - // "Month,Year" button inside expanded calender section
  - target: CalendarView#CalendarControl > Border > Grid > Grid > Button#PreviousButton > ContentPresenter#Text@CommonStates
    styles:
      - Background:=$PillButton
      - CornerRadius=25
      - BorderBrush:=$PillButtonBorder
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.14" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.02" ScaleY="1" />
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1.02" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.06" ScaleY="1.04" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.96" ScaleY="0.95" />
      - // Previous button inside expanded section of calender
  - target: CalendarView#CalendarControl > Border > Grid > Grid > Button#NextButton > ContentPresenter#Text@CommonStates
    styles:
      - Background:=$PillButton
      - CornerRadius=25
      - BorderBrush:=$PillButtonBorder
      - BorderThickness=1
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.14" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.02" ScaleY="1" />
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1.02" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.06" ScaleY="1.04" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.96" ScaleY="0.95" />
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
      - Margin=6,7,6,7
      - BorderThickness=1
      - BorderBrush:=$SoftButtonBorder
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
  - target: ActionCenter.ClockCalendarView#ClockCalendarView > Grid > Grid#CalendarSection > ActionCenter.FocusSessionControl#FocusSessionControl > Grid#FocusGrid > Grid > Grid#FocusStateGrid > Grid#FocusTimeSelector > Button#DecreaseTimeButton > ContentPresenter#ContentPresenter
    styles:
      - Background:=$PillButton
      - CornerRadius=15
      - BorderBrush:=$PillButtonBorder
      - BorderThickness=1
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.15" />
      - RenderTransformOrigin=0.5,0.5
      - // Decrease time button in focus time tray (which is already inside bottom tray of win+N popup)
  - target: ActionCenter.ClockCalendarView#ClockCalendarView > Grid > Grid#CalendarSection > ActionCenter.FocusSessionControl#FocusSessionControl > Grid#FocusGrid > Grid > Grid#FocusStateGrid > Grid#FocusTimeSelector > Button#IncreaseTimeButton > ContentPresenter#ContentPresenter
    styles:
      - Background:=$PillButton
      - CornerRadius=15
      - BorderBrush:=$PillButtonBorder
      - BorderThickness=1
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.15" />
      - RenderTransformOrigin=0.5,0.5
      - // Increase time button in focus time tray (which is already inside bottom tray of win+N popup)
  - target: ActionCenter.ClockCalendarView#ClockCalendarView > Grid > Grid#CalendarSection > ActionCenter.FocusSessionControl#FocusSessionControl > Grid#FocusGrid > Grid > Grid#FocusControlGrid
    styles:
      - Background:=$PillButton
      - CornerRadius=14
      - BorderBrush:=$PillButtonBorder
      - BorderThickness=1
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.2" />
      - RenderTransformOrigin=0.5,0.5
      - // Focus button in focus time tray (which is already inside bottom tray of win+N popup)
  - target: Windows.UI.Xaml.Controls.Grid#ControlCenterRegion
    styles:
      - Background:=$ControlCenterGlass
      - CornerRadius=45
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="0.02" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.2" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.75" /><GradientStop Color="{ThemeResource OuterPanelBorderBottom}" Offset="0.85" /><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="1" /></LinearGradientBrush>
      - Height=Auto
  - target: Windows.UI.Xaml.Controls.Grid#L1Grid > Border
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource TopGlassSheenBright}" Offset="0" /><GradientStop Color="{ThemeResource TopGlassSheenSoft}" Offset="0.015" /><GradientStop Color="{ThemeResource TopGlassSheenSoft}" Offset="0.025" /><GradientStop Color="#00000000" Offset="0.06" /><GradientStop Color="#00000000" Offset="1" /></LinearGradientBrush>
      - // A layer that controls background of only first page (exclude expanded sections) of win+a popup but without bottom tray
  - target: ControlCenter.PaginatedToggleButton#ToggleButton
    styles:
      - CornerRadius=24
  - target: ControlCenter.PaginatedToggleButton#SplitL2Button
    styles:
      - CornerRadius=16
  - target: ControlCenter.PaginatedToggleButton#ToggleButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=24
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=<LinearGradientBrush StartPoint="0.4,0" EndPoint="0.6,1"><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource ElementBorderMid}" Offset="0.3" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.45" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.55" /><GradientStop Color="{ThemeResource ElementBorderMid}" Offset="0.7" /><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="1" /></LinearGradientBrush>
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.18" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - RenderTransform@Checked:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@CheckedPointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@CheckedPressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - Background@Normal:=$TurnedOffBg
      - Background@PointerOver:=$TurnedOffBg
      - Background@Pressed:=$TurnedOffBg
      - Background@Disabled:=$TurnedOffBg
      - Background@Checked:=$TurnedOnBg
      - Background@CheckedPointerOver:=$TurnedOnBg
      - Background@CheckedPressed:=$TurnedOnBg
      - Background@CheckedDisabled:=$TurnedOnBg
      - Shadow:=<ThemeShadow />
      - Translation=0,0,8
      - // Controls border & corner radius of button in action center like "Wifi", Bluetooth, "Flight mode", "Accessibility", "Energy Saver", "Live captions", ""Night light", "Mobile hotspot", "Nearby sharing", "Cast", "Project" 
  - target: ControlCenter.PaginatedToggleButton#SplitL2Button > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=16
      - BorderThickness=$ElementBorderThickness
      - BorderBrush:=$ElementBorderBrush
      - Margin=3,6,4,6
      - Shadow:=<ThemeShadow />
      - Translation=0,0,12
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
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.18" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - RenderTransform@Checked:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@CheckedPointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@CheckedPressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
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
  - target: ControlCenter.VolumeMixerList > * > Windows.UI.Xaml.Controls.Primitives.ToggleButton
    styles:
      - CornerRadius={{MixerBtnHyt==``?20:max(18,min(34,MixerBtnHyt*0.5))}}
      - // Circular clip for Headphones & app mute buttons inside Volume mixer
  - target: ControlCenter.VolumeMixerList > * > Windows.UI.Xaml.Controls.Primitives.ToggleButton > ContentPresenter#ContentPresenter
    styles:
      - ActualHeight=>MixerBtnHyt
      - CornerRadius={{MixerBtnHyt==``?20:max(18,min(34,MixerBtnHyt*0.5))}}
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=$GlassButtonBorder
      - // Frosted circular glass button for Headphones & app icons next to Volume mixer sliders
  - target: ControlCenter.VolumeMixerList > StackPanel > Grid > Button
    styles:
      - CornerRadius={{MixerGearHyt==``?18:max(14,min(28,MixerGearHyt*0.5))}}
      - // Circular clip for Settings gear button next to "Volume mixer"
  - target: ControlCenter.VolumeMixerList > StackPanel > Grid > Button > ContentPresenter#ContentPresenter
    styles:
      - ActualHeight=>MixerGearHyt
      - CornerRadius={{MixerGearHyt==``?18:max(14,min(28,MixerGearHyt*0.5))}}
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=$SoftButtonBorder
      - // Frosted circular glass button for Settings gear next to "Volume mixer"
  - target: ControlCenter.VolumeMixerList > StackPanel > Grid > Button > ContentPresenter#ContentPresenter > Windows.UI.Xaml.Controls.FontIcon
    styles:
      - RenderTransform:=<ScaleTransform ScaleX="1.5" ScaleY="1.5" />
      - RenderTransformOrigin=0.5,0.5
      - // Volume mixer settings gear icon
  - target: Windows.UI.Xaml.Controls.Grid#SliderContainer
    styles:
      - Margin=0,-4,0,0
      - // the container that control both the volume & brightness slider
  - target: ScrollViewer > ScrollContentPresenter > Border > ControlCenter.ControlCenterPage > Grid#RootGrid > Grid#RootContent > Grid#ControlCenterRegion > ControlCenter.ControlCenterView#ControlCenterView > Grid#RootGrid > Grid#L1Grid > ContentControl#SlidersGroup > ContentPresenter > GridView#RootGridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > GridViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root > ContentControl > ContentPresenter > ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Button > ContentPresenter#ContentPresenter > Microsoft.UI.Xaml.Controls.AnimatedIcon#BrightnessPlayer
    styles:
      - RenderTransform:=<ScaleTransform ScaleX="1.1" ScaleY="1.1" />
      - RenderTransformOrigin=0.53,0.53
      - // Controls the brightness icon next to brightness slider
  - target: ScrollViewer > ScrollContentPresenter > Border > ControlCenter.ControlCenterPage > Grid#RootGrid > Grid#RootContent > Grid#ControlCenterRegion > ControlCenter.ControlCenterView#ControlCenterView > Grid#RootGrid > Grid#L1Grid > ContentControl#SlidersGroup > ContentPresenter > GridView#RootGridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > GridViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root > ContentControl > ContentPresenter > ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Button > ContentPresenter#ContentPresenter
    styles:
      - ActualHeight=>BrightnessButtonHyt
      - CornerRadius={{ max(20, min(34, BrightnessButtonHyt * 0.5)) }}
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=$GlassButtonBorder
      - Shadow:=<ThemeShadow />
      - Translation=0,0,12
      - // Controls the bg, border, etc of brightness icon next to brightness slider
  - target: ScrollViewer > ScrollContentPresenter > Border > ControlCenter.ControlCenterPage > Grid#RootGrid > Grid#RootContent > Grid#ControlCenterRegion > ControlCenter.ControlCenterView#ControlCenterView > Grid#RootGrid > Grid#L1Grid > ContentControl#SlidersGroup > ContentPresenter > GridView#RootGridView > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel > GridViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root > ContentControl > ContentPresenter > ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Windows.UI.Xaml.Controls.Primitives.ToggleButton > ContentPresenter#ContentPresenter > Microsoft.UI.Xaml.Controls.AnimatedIcon
    styles:
      - RenderTransform:=<ScaleTransform ScaleX="1.19" ScaleY="1.19" />
      - RenderTransformOrigin=0.5,0.5
      - // Controls the volume speaker button next to volume slider
  - target: ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Windows.UI.Xaml.Controls.Primitives.ToggleButton
    styles:
      - CornerRadius=20
  - target: ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Windows.UI.Xaml.Controls.Primitives.ToggleButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - ActualHeight=>VolButtonHyt
      - Margin:=1.2,0,0,0
      - CornerRadius={{ max(20, min(34, VolButtonHyt * 0.5)) }}
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=$GlassButtonBorder
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.95" ScaleY="0.95" />
      - Shadow:=<ThemeShadow />
      - Translation=0,0,12
      - // Controls the bg, border, etc of volume speaker button next to volume slider (it's used to turn off/on sound with a click)
  - target: Windows.UI.Xaml.Shapes.Rectangle#HorizontalTrackRect
    styles:
      - Height=20
      - Fill:=$overlay
      - RadiusY=10
      - RadiusX=10
      - Margin=0,-2,20,0
      - Stroke:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.2" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.5" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.8" /><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="1" /></LinearGradientBrush>
      - StrokeThickness=1
  - target: Windows.UI.Xaml.Shapes.Rectangle#HorizontalDecreaseRect
    styles:
      - Height=18
      - RadiusY=10
      - RadiusX=10
      - Margin=0,-12,-20,-10
      - Fill:=$ElementSysColor
  - target: Windows.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb
    styles:
      - Visibility=Visible
      - Height=26
      - Width=40
      - Margin=0,0,0,2
  - target: Windows.UI.Xaml.Controls.Primitives.Thumb#HorizontalThumb > Windows.UI.Xaml.Controls.Border@CommonStates
    styles:
      - CornerRadius=12
      - Background:=<WindhawkBlur BlurAmount="3" TintColor="{ThemeResource SliderThumbBg}" />
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderBrightEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.28" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.4" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.6" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.72" /><GradientStop Color="{ThemeResource ButtonBorderBrightEdge}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.08" ScaleY="1.08" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.2" ScaleY="0.96" />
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
  - target: ControlCenter.AccessibleItemContainer > Grid#RootGrid > ContentControl#QuickActionContentControl > ContentPresenter > Grid > Button#VolumeL2Button > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=19
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=$SoftButtonBorder
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.04" ScaleY="1.04" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - Margin:=0,0,1.2,0
      - // Controls Bg, border & animation of the "Select a sound output" button
  - target: Windows.UI.Xaml.Controls.ListViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root
    styles:
      - CornerRadius=15
      - // Control the whitish highlight on output devices, spatial audio & project options in "Select a sound output" expanded section
  - target: Windows.UI.Xaml.Controls.Grid#FooterGrid
    styles:
      - Background=Transparent
      - BorderThickness=0
      - Margin=10,0,10,0
  - target: Windows.UI.Xaml.Controls.Button[AutomationProperties.AutomationId=Microsoft.QuickAction.Battery]
    styles:
      - Margin=0
      - CornerRadius=18
      - // Battery Icon at bottom tray in action center
  - target: Windows.UI.Xaml.Controls.Button[AutomationProperties.AutomationId=Microsoft.QuickAction.Battery] > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=18
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=$SoftButtonBorder
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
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
      - // Controls Setting button at bottom tray in action center
  - target: ItemsControl#RightFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button#FooterButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=18
      - Padding=0
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=$SoftButtonBorder
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - // Controls Bg, border, etc of Setting button at bottom tray in action center
  - target: Microsoft.UI.Xaml.Controls.AnimatedIcon#FooterButtonIcon
    styles:
      - RenderTransform:=<ScaleTransform ScaleX="1.2" ScaleY="1.2" />
      - RenderTransformOrigin=0.5,0.5
      - // Worked for height & width of setting icon
  - target: QuickActions.ControlCenter.AccessibleWindow#PageWindow > ContentPresenter > Grid#FullScreenPageRoot
    styles:
      - Background:=Transparent
  - target: Windows.UI.Xaml.Controls.ContentPresenter#PageHeader
    styles:
      - Background:=$L2HeaderGlass
      - CornerRadius=25.5
      - Margin=10,10,10,0
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.2" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.5" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.8" /><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=1.2,1,1.2,1
      - ActualHeight=>L2HeaderH
      - Canvas.ZIndex=10
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="-50" FromVerticalOffset="-16" /></TransitionCollection>
      - ContentTransitions:=<TransitionCollection><ContentThemeTransition HorizontalOffset="-20" VerticalOffset="-24" /></TransitionCollection>
      - // Floating frosted top pill for expanded quick settings pages
      - // Transitions control floating pill's animations & ContentTransition controls animations of the inner header's like "Your Devices", "Available Devices" etc
  - target: Windows.UI.Xaml.Controls.ContentPresenter#PageHeader > Windows.UI.Xaml.Controls.Border
    styles:
      - Background=Transparent
      - BorderThickness=0
  - target: Windows.UI.Xaml.Controls.Button#BackButton
    styles:
      - CornerRadius=25
      - // back button that you press when you want to exit the expanded sections of each quick setting
  - target: Windows.UI.Xaml.Controls.Button#BackButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=25
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderBrightEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.28" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.4" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.6" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.72" /><GradientStop Color="{ThemeResource ButtonBorderBrightEdge}" Offset="1" /></LinearGradientBrush>
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="0.95" ScaleY="0.93" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1" ScaleY="0.98" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.92" ScaleY="0.9" />
      - // Control bg & borders of "Windows.UI.Xaml.Controls.Button#BackButton"
  - target: ContentPresenter#PageContent > Grid > Grid > ItemsControl#LeftFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button
    styles:
      - Margin=15,0,0,0
      - CornerRadius=20
      - Padding=0
      - // "More Wi-Fi settings" button in Wifi's expanded section
  - target: ContentPresenter#PageContent > Grid > Grid > ItemsControl#LeftFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button > Grid#RootGrid@CommonStates
    styles:
      - CornerRadius=21
      - Padding=11,3,11,4
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=$SoftButtonBorder
      - Shadow:=<ThemeShadow />
      - Translation=0,0,16
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - // Controls Bg, border, shadow, animation of "More Wi-Fi settings" button in Wifi's expanded section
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
  - target: ContentPresenter#PageContent > Grid > Grid > ItemsControl#RightFooter > ItemsPresenter > StackPanel > ContentPresenter > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button#FooterButton > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=18
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=$SoftButtonBorder
      - Shadow:=<ThemeShadow />
      - Translation=0,0,32
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - // Bg & border for Speed test & Refresh buttons at bottom-right of Wi-Fi's expanded section
  - target: NetworkUX.View.SettingsListViewItem > * > StackPanel > StackPanel > Button[5], NetworkUX.View.SettingsListViewItem > * > StackPanel > Grid > Button[1], NetworkUX.View.VPNPreCFE > StackPanel > StackPanel > Button, Button#MbbConnectButton, Button[AutomationProperties.AutomationId=ConnectCoordinatedSet], Button[AutomationProperties.AutomationId=ButtonOk]
    styles:
      - CornerRadius=15.5
      - // Wi-Fi "Connect", matched by position since it has no name and its automation ID changes per network, and the first button of sign-in prompts, such as "Next"
      - // VPN and cellular networks "Connect"
      - // Bluetooth "Connect" and "Yes" while pairing
  - target: NetworkUX.View.SettingsListViewItem > * > StackPanel > StackPanel > Button[5] > ContentPresenter#ContentPresenter@CommonStates, NetworkUX.View.SettingsListViewItem > * > StackPanel > Grid > Button[1] > ContentPresenter#ContentPresenter@CommonStates, NetworkUX.View.VPNPreCFE > StackPanel > StackPanel > Button > ContentPresenter#ContentPresenter@CommonStates, Button#MbbConnectButton > ContentPresenter#ContentPresenter@CommonStates, Button[AutomationProperties.AutomationId=ConnectCoordinatedSet] > ContentPresenter#ContentPresenter@CommonStates, Button[AutomationProperties.AutomationId=ButtonOk] > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=15.5
      - Background@Normal:=$ActionCenterButton
      - Background@PointerOver:=$TurnedOffBg
      - Background@Pressed:=$ExpandedControlBG
      - BorderThickness=1
      - BorderBrush:=$SoftButtonBorder
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.75
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.04" ScaleY="1.04" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - // Bg & border for the buttons above
  - target: NetworkUX.View.SettingsListViewItem > * > Button#CancelButton, NetworkUX.View.SettingsListViewItem > * > StackPanel > Grid > Button[2], Button#DisconnectButton, Button#MbbDisconnectButton, Button[AutomationProperties.AutomationId=ButtonDisconnect], Button[AutomationProperties.AutomationId=ButtonCancel], Button[AutomationProperties.AutomationId=CancelPairingCoordinatedSet], Button[AutomationProperties.AutomationId=ButtonRemoveDevice], Border#WADFeatureFooter > Grid > Button[2]
    styles:
      - CornerRadius=15.5
      - // Wi-Fi, VPN and cellular networks "Cancel" while connecting, the second button of sign-in prompts, such as "Cancel", and "Disconnect"
      - // Bluetooth devices and wireless displays "Disconnect", "Cancel" and "Remove device"
      - // Cast page footer "Disconnect", which has no name or automation ID
  - target: NetworkUX.View.SettingsListViewItem > * > Button#CancelButton > ContentPresenter#ContentPresenter@CommonStates, NetworkUX.View.SettingsListViewItem > * > StackPanel > Grid > Button[2] > ContentPresenter#ContentPresenter@CommonStates, Button#DisconnectButton > ContentPresenter#ContentPresenter@CommonStates, Button#MbbDisconnectButton > ContentPresenter#ContentPresenter@CommonStates, Button[AutomationProperties.AutomationId=ButtonDisconnect] > ContentPresenter#ContentPresenter@CommonStates, Button[AutomationProperties.AutomationId=ButtonCancel] > ContentPresenter#ContentPresenter@CommonStates, Button[AutomationProperties.AutomationId=CancelPairingCoordinatedSet] > ContentPresenter#ContentPresenter@CommonStates, Button[AutomationProperties.AutomationId=ButtonRemoveDevice] > ContentPresenter#ContentPresenter@CommonStates, Border#WADFeatureFooter > Grid > Button[2] > ContentPresenter#ContentPresenter@CommonStates
    styles:
      - CornerRadius=15.5
      - Background@Normal:=$ActionCenterButton
      - Background@PointerOver:=<WindhawkBlur BlurAmount="12" TintColor="#A5C42B1C" TintSaturation="1.5" />
      - Background@Pressed:=<WindhawkBlur BlurAmount="12" TintColor="#D09A1B12" TintSaturation="1.5" />
      - BorderThickness=1
      - BorderBrush:=$SoftButtonBorder
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.75
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.04" ScaleY="1.04" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - // Bg & border for the buttons above (red on hover/press)
  - target: ContentPresenter#PageContent > Grid > ItemsControl#Footer > ItemsPresenter > StackPanel > ContentPresenter > Border > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button
    styles:
      - Margin=15,3,0,0
      - CornerRadius=20
      - Padding=0
      - // "More Bluetooth/Accessibility/Project/Power settings" button in their expanded sections
  - target: Border#WADFeatureFooter > Grid > Button[1]
    styles:
      - Margin=15,0,0,0
      - CornerRadius=20
      - Padding=0
      - // "More cast settings" button in Cast's expanded section
  - target: ContentPresenter#PageContent > Grid > ItemsControl#Footer > ItemsPresenter > StackPanel > ContentPresenter > Border > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button > Grid#RootGrid@CommonStates, Border#WADFeatureFooter > Grid > Button > Grid#RootGrid@CommonStates
    styles:
      - CornerRadius=21
      - Padding=11,3,11,4
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=$SoftButtonBorder
      - Shadow:=<ThemeShadow />
      - Translation=0,0,16
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform@Normal:=<ScaleTransform ScaleX="1" ScaleY="1" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.03" ScaleY="1.03" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.97" ScaleY="0.97" />
      - // Bg, Border, etc for "More Bluetooth/Accessibility/Project/Power settings" button in their expanded sections
  - target: ContentPresenter#PageContent > Grid > ItemsControl#Footer > ItemsPresenter > StackPanel > ContentPresenter > Border > ItemsControl > ItemsPresenter > StackPanel > ContentPresenter > ContentControl > ContentPresenter > Button > Grid#RootGrid > ContentPresenter#Content > TextBlock, Border#WADFeatureFooter > Grid > Button > Grid#RootGrid > ContentPresenter#Content > TextBlock
    styles:
      - FontSize=13
      - // "More Bluetooth/Accessibility/Project/Power settings" text in their expanded sections
  - target: ContentPresenter#PageContent
    styles:
      - Background:=Transparent
      - Grid.Row=0
      - Grid.RowSpan=3
      - Canvas.ZIndex=-1
      - ContentTransitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="-40" FromVerticalOffset="0" /></TransitionCollection>
      - // Extends expanded page content behind the floating top header pill
  - target: ContentPresenter#PageContent > Grid > Border > * > ScrollContentPresenter#ScrollContentPresenter, ScrollViewer#ListContent > Border > Grid > ScrollContentPresenter#ScrollContentPresenter
    styles:
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="-10" FromVerticalOffset="0" /></TransitionCollection>
      - // Slides only the inner L2 content horizontally without moving the glass backdrop or double-animating the footer
  - target: ContentPresenter#PageContent > * > Windows.UI.Xaml.Controls.ListView, NetworkUX.View.SettingsListView, DevicesFlowUI.View.NoKeyboardFocusListView
    styles:
      - ItemContainerTransitions:=<TransitionCollection><RepositionThemeTransition /></TransitionCollection>
      - // Removes Windows' default bottom-up ListView item entrance while keeping smooth expand/collapse reflow
  - target: ContentPresenter#PageContent > * > ItemsPresenter > ItemsStackPanel
    styles:
      - ChildrenTransitions:=<TransitionCollection><RepositionThemeTransition /></TransitionCollection>
      - // Catches any other custom ListView subclass inside L2 pages
  - target: ContentPresenter#PageContent > Grid > Border
    styles:
      - Background:=$ExpandedControlBG
      - CornerRadius=45
      - Margin=0
      - Grid.Row=0
      - Grid.RowSpan=3
      - Canvas.ZIndex=-1
      - // Extends Wi-Fi, Bluetooth, Cast, Project, Power, Sound lists behind the bottom footer
  - target: ScrollViewer#ListContent
    styles:
      - Background:=$ExpandedControlBG
      - CornerRadius=45
      - Margin=0
      - Grid.Row=0
      - Grid.RowSpan=3
      - Canvas.ZIndex=-1
      - // Extends Accessibility list behind the bottom footer
  - target: ContentPresenter#PageContent > Grid > Grid
    styles:
      - Background=Transparent
      - BorderThickness=0
      - Canvas.ZIndex=10
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="-50" FromVerticalOffset="50" /></TransitionCollection>
      - // Floats Wi-Fi/Project/Power bottom footer above scrolling list and removes its 1px border
  - target: ContentPresenter#PageContent > Grid > Grid > Border, ContentPresenter#PageContent > Grid > ItemsControl#Footer > ItemsPresenter > StackPanel > ContentPresenter > Border
    styles:
      - Background=Transparent
      - BorderThickness=0
      - // Removes any remaining 1px top divider line on L2 bottom footers
  - target: ContentPresenter#PageContent > Grid > ItemsControl#Footer, Border#WADFeatureFooter
    styles:
      - Canvas.ZIndex=10
      - Transitions:=<TransitionCollection><EntranceThemeTransition FromHorizontalOffset="-50" FromVerticalOffset="50" /></TransitionCollection>
      - // Floats Bluetooth, Accessibility, Cast bottom footers above scrolling list
  - target: ScrollViewer#ListContent > Border > Grid > ScrollContentPresenter#ScrollContentPresenter > StackPanel, ScrollViewer#ListContent > Border > Grid > ScrollContentPresenter#ScrollContentPresenter > Grid, ScrollViewer#ListContent > Border > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsControl, ContentPresenter#PageContent > Grid > Border > * > ScrollContentPresenter#ScrollContentPresenter > StackPanel, ContentPresenter#PageContent > Grid > Border > * > ScrollContentPresenter#ScrollContentPresenter > Grid, ContentPresenter#PageContent > Grid > Border > * > Border > ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel
    styles:
      - Margin=0,{{L2HeaderH==``?68:max(58,min(95,L2HeaderH+16))}},0,{{L2HeaderH==``?60:max(50,min(85,L2HeaderH+8))}}
      - // Offsets initial top/bottom scroll items across Wi-Fi, Bluetooth, Accessibility, Power & Battery
  - target: ContentPresenter#PageContent > Grid > Border > * > ScrollContentPresenter#ScrollContentPresenter > * > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel
    styles:
      - Margin=0
      - // Resets nested inner ListViews in Bluetooth & Cast so sections stay tightly spaced
  - target: DevicesFlowUI.View.NoKeyboardFocusListView#displayTopologyList > Border > ScrollViewer#ScrollViewer > Border#Root > Grid > ScrollContentPresenter#ScrollContentPresenter > ItemsPresenter > ItemsStackPanel
    styles:
      - Margin=0,{{L2HeaderH==``?68:max(58,min(95,L2HeaderH+16))}},0,{{L2HeaderH==``?60:max(50,min(85,L2HeaderH+8))}}
      - // Offsets Project's displayTopologyList items below the floating pill while keeping under-pill scroll bleed
  - target: DevicesFlowUI.ConnectableDevicesControl#ConnectableDevicesControl > ContentControl#ConnectableDevicesContentControl > ContentPresenter > Grid > StackPanel[2]
    styles:
      - Margin=0,{{L2HeaderH==``?64:max(54,min(90,L2HeaderH+12))}},0,0
      - // Pushes Cast's "Available displays" header below the floating top pill without affecting Bluetooth's scroller
  - target: NetworkUX.View.SettingsListViewItem > Windows.UI.Xaml.Controls.Primitives.ListViewItemPresenter#Root
    styles:
      - CornerRadius=15
      - // Control the whitish highlight that appear on wifi options inside wifi's expanded section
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
      - // the knob that appears inside the same toggle when that quick setting is turned off
  - target: Windows.UI.Xaml.Controls.Border#SwitchKnobOn
    styles:
      - CornerRadius=9
      - RenderTransform:=<TranslateTransform X="5" Y="0" />
      - // the knob that appears inside the same toggle when that quick setting is turned on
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
      - Canvas.ZIndex=1
  - target: Windows.UI.Xaml.Controls.Grid#MediaTransportControlsRegion
    styles:
      - ActualWidth=>MediaCardW
      - Height={{$MediaH}}
      - CornerRadius={{$MediaCardRadius}}
      - Background:=$ControlCenterGlass
      - Margin=0,0,0,{{max(9,min(14,$MediaH*0.064))}}
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.1" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.9" /><GradientStop Color="{ThemeResource ButtonBorderSoftEdge}" Offset="1" /></LinearGradientBrush>
      - VerticalAlignment=Top
      - // Main layer behind media control popup
  - target: Grid#MediaTransportControlsRoot
    styles:
      - Background:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource TopGlassSheenBright}" Offset="0" /><GradientStop Color="{ThemeResource TopGlassSheenSoft}" Offset="0.03" /><GradientStop Color="#00000000" Offset="0.16" /><GradientStop Color="#00000000" Offset="0.82" /><GradientStop Color="{ThemeResource TopGlassSheenSoft}" Offset="0.95" /><GradientStop Color="{ThemeResource TopGlassSheenBright}" Offset="1" /></LinearGradientBrush>
      - BorderThickness=0
      - CornerRadius={{$MediaCardRadius}}
      - // Subtle specular sheen inside media controls popup
  - target: Windows.UI.Xaml.Controls.Image#IconImage
    styles:
      - Visibility=Collapsed
      - // Hide app icon so app name sits cleanly above song title
  - target: Windows.UI.Xaml.Controls.TextBlock#AppNameText
    styles:
      - FontSize={{max(11.5,min(14,$MediaW*0.0347))}}
      - Opacity=0.78
      - Margin={{$MediaRightColX}},{{$MediaAppTop}},0,0
      - // Media source/app name aligned flush with right-hand track info column
  - target: ControlCenter.ControlCenterPage > Grid#RootGrid > Grid#RootContent > ControlCenter.MediaTransportControls#MediaTransportControls > Grid#MediaTransportControlsRegion > Grid#MediaTransportControlsRoot > Grid > Button#SessionSwitchButton > Grid > ContentPresenter#ContentPresenter
    styles:
      - CornerRadius={{SessionBtnH==``?16:max(14,min(25,SessionBtnH*0.5))}}
      - Background:=$ActionCenterButton
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource ButtonBorderBrightEdge}" Offset="0.0" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.25" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.38" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.62" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.75" /><GradientStop Color="{ThemeResource ButtonBorderBrightEdge}" Offset="1" /></LinearGradientBrush>
      - // Controls Bg, border, etc of Session Switch button at top-right in Media Player.
  - target: ControlCenter.ControlCenterPage > Grid#RootGrid > Grid#RootContent > ControlCenter.MediaTransportControls#MediaTransportControls > Grid#MediaTransportControlsRegion > Grid#MediaTransportControlsRoot > Grid > Button#SessionSwitchButton > Grid@CommonStates
    styles:
      - ActualHeight=>SessionBtnH
      - RenderTransform:=<ScaleTransform ScaleX="1.28" ScaleY="1.28" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.32" ScaleY="1.32" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="1.15" ScaleY="1.15" />
      - RenderTransformOrigin=0.5,0.5
      - // Controls the touch/bounce animation of Session switch button in Media Player.
  - target: Windows.UI.Xaml.Controls.Grid#AlbumTextAndArtContainer
    styles:
      - Grid.Row=0
      - Grid.RowSpan=3
      - Height=Auto
      - VerticalAlignment=Stretch
      - Margin=0
      - // Spans full card height so large left album art centers cleanly
  - target: Windows.UI.Xaml.Controls.Grid#ThumbnailImage
    styles:
      - Visibility=Visible
      - Grid.Column=0
      - Grid.ColumnSpan=2
      - Width={{$MediaArtSize}}
      - Height={{$MediaArtSize}}
      - CornerRadius=0
      - HorizontalAlignment=Left
      - VerticalAlignment=Center
      - Margin={{$MediaArtLeft}},0,0,0
      - Padding=0
      - // Large sharp square album artwork anchored on the left (concentric radius inside card)
  - target: Windows.UI.Xaml.Controls.Grid#ThumbnailImage > Windows.UI.Xaml.Controls.Border
    styles:
      - ActualWidth=>MediaArtW
      - CornerRadius={{$MediaArtRadius}}
  - target: ContentPresenter#Content > StackPanel > TextBlock#TitleText
    styles:
      - FontSize=13
  - target: ContentPresenter#Content > StackPanel > TextBlock#StatusText
    styles:
      - FontSize=13
  - target: Windows.UI.Xaml.Controls.StackPanel#PrimaryAndSecondaryTextContainer
    styles:
      - Grid.Column=0
      - Grid.ColumnSpan=2
      - HorizontalAlignment=Stretch
      - VerticalAlignment=Top
      - Margin={{$MediaRightColX}},{{$MediaTextTop}},{{$MediaRightEdge}},0
      - Padding=0
      - Background=Transparent
      - BorderThickness=0
      - CornerRadius=0
      - // Track title & artist directly on main glass surface with dynamic right-column width
  - target: Windows.UI.Xaml.Controls.StackPanel#PrimaryAndSecondaryTextContainer > Windows.UI.Xaml.Controls.TextBlock#TitleText
    styles:
      - FontSize={{max(15.5,min(20,$MediaW*0.0472))}}
      - FontWeight=Bold
      - TextTrimming=CharacterEllipsis
      - MaxLines=1
      - // Prominent song title
  - target: Windows.UI.Xaml.Controls.StackPanel#PrimaryAndSecondaryTextContainer > Windows.UI.Xaml.Controls.TextBlock#SubtitleText
    styles:
      - FontSize={{max(12,min(15,$MediaW*0.0361))}}
      - Opacity=0.8
      - TextTrimming=CharacterEllipsis
      - MaxLines=1
      - Margin=0,{{max(1,min(3,$MediaH*0.012))}},0,0
      - // Secondary artist name
  - target: Windows.UI.Xaml.Controls.ListView#MediaButtonsListView
    styles:
      - HorizontalAlignment=Left
      - VerticalAlignment=Bottom
      - Width=Auto
      - Height=Auto
      - Margin={{$MediaRightColX}},0,{{$MediaRightEdge}},{{$MediaPillBottom}}
      - Padding=0
      - Canvas.ZIndex=5
      - // Positions unified playback pill cleanly below track info with zero overlap
  - target: Windows.UI.Xaml.Controls.ListView#MediaButtonsListView > Windows.UI.Xaml.Controls.ItemsPresenter > Windows.UI.Xaml.Controls.StackPanel
    styles:
      - ActualHeight=>MediaPillH
      - Orientation=Horizontal
      - HorizontalAlignment=Center
      - VerticalAlignment=Center
      - Spacing={{$MediaPillSpacing}}
      - Padding={{$MediaPillPadX}},{{$MediaPillPadY}},{{$MediaPillPadX}},{{$MediaPillPadY}}
      - CornerRadius={{$MediaPillRadius}}
      - Background:=<WindhawkBlur BlurAmount="12" TintColor="{ThemeResource MediaPillBg}" TintSaturation="1.5" />
      - BorderThickness=1.2,1,1.2,1
      - BorderBrush:=$GlassButtonBorder
      - Shadow:=<ThemeShadow />
      - Translation=0,0,8
      - // Unified frosted pill container wrapping Previous, Play/Pause, and Next
  - target: Windows.UI.Xaml.Controls.ListView#MediaButtonsListView > Windows.UI.Xaml.Controls.ItemsPresenter > Windows.UI.Xaml.Controls.StackPanel > Windows.UI.Xaml.Controls.ListViewItem
    styles:
      - MinWidth=0
      - Width=Auto
      - MinHeight=0
      - Height=Auto
      - Padding=0
      - Margin=0
      - HorizontalContentAlignment=Center
      - VerticalContentAlignment=Center
      - // Removes stock wide item spacing so all three buttons fit inside the pill
  - target: Windows.UI.Xaml.Controls.Primitives.RepeatButton#PreviousButton
    styles:
      - Width={{$MediaSideBtn}}
      - Height={{$MediaSideBtn}}
      - MinWidth=0
      - Padding=0
      - Margin=0
  - target: Windows.UI.Xaml.Controls.Primitives.RepeatButton#PreviousButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Foreground:=<SolidColorBrush Color="{ThemeResource MediaControlIconFg}" />
      - Foreground@Disabled:=<SolidColorBrush Color="{ThemeResource MediaControlIconFg}" Opacity="0.4" />
      - Background@Normal:=Transparent
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.16" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.26" />
      - Background@Disabled:=Transparent
      - BorderThickness=0
      - CornerRadius={{$MediaSideBtn*0.5}}
      - Width={{$MediaSideBtn}}
      - Height={{$MediaSideBtn}}
      - Canvas.ZIndex=10
      - // Previous button inside unified pill
  - target: Windows.UI.Xaml.Controls.Button#PlayPauseButton
    styles:
      - Width={{$MediaPlayBtn}}
      - Height={{$MediaPlayBtn}}
      - MinWidth=0
      - Padding=0
      - Margin=0
  - target: Windows.UI.Xaml.Controls.Button#PlayPauseButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Foreground:=<SolidColorBrush Color="{ThemeResource MediaPlayBtnFg}" />
      - Background@Normal:=<SolidColorBrush Color="{ThemeResource MediaPlayBtnBg}" Opacity="0.95" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource MediaPlayBtnBgHover}" Opacity="1" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource MediaPlayBtnBgPressed}" Opacity="0.9" />
      - BorderThickness=0
      - CornerRadius={{$MediaPlayBtn*0.5}}
      - Width={{$MediaPlayBtn}}
      - Height={{$MediaPlayBtn}}
      - Canvas.ZIndex=10
      - // Prominent circular Play/Pause button in center of unified pill
  - target: Windows.UI.Xaml.Controls.Primitives.RepeatButton#NextButton
    styles:
      - Width={{$MediaSideBtn}}
      - Height={{$MediaSideBtn}}
      - MinWidth=0
      - Padding=0
      - Margin=0
  - target: Windows.UI.Xaml.Controls.Primitives.RepeatButton#NextButton > Windows.UI.Xaml.Controls.ContentPresenter#ContentPresenter@CommonStates
    styles:
      - Foreground:=<SolidColorBrush Color="{ThemeResource MediaControlIconFg}" />
      - Foreground@Disabled:=<SolidColorBrush Color="{ThemeResource MediaControlIconFg}" Opacity="0.4" />
      - Background@Normal:=Transparent
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.16" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource SystemChromeAltHighColor}" Opacity="0.26" />
      - Background@Disabled:=Transparent
      - BorderThickness=0
      - CornerRadius={{$MediaSideBtn*0.5}}
      - Width={{$MediaSideBtn}}
      - Height={{$MediaSideBtn}}
      - Canvas.ZIndex=10
      - // Next button inside unified pill
  - target: Grid#ToastPeekRegion
    styles:
      - Background=Transparent
      - Grid.Column=0
      - Grid.Row=2
  - target: ActionCenter.FlexibleToastView#FlexibleNormalToastView
    styles:
      - Background:=Transparent
  - target: Border#ToastBackgroundBorder, Border#ToastBackgroundBorder2
    styles:
      - BorderThickness=1
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.2" /><GradientStop Color="{ThemeResource ButtonBorderMid}" Offset="0.5" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.8" /><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="1" /></LinearGradientBrush>
      - CornerRadius=40
      - Margin=-1,0,-1,0
      - Background:=$ControlCenterGlass
  - target: Grid#ToastContentExpandedGrid
    styles:
      - CornerRadius=40
      - // Clips a hero image at the top of a toast to the toast's corners
  - target: Windows.UI.Xaml.Controls.Border#ToastBorder
    styles:
      - BorderThickness=10
  - target: Border#JumpListRestyledAcrylic
    styles:
      - Background:=$GlassDark
      - BorderThickness=0.4,1,0.4,0.3
      - CornerRadius=33
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.2" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.5" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.8" /><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="1" /></LinearGradientBrush>
      - Margin=-7,-3,-5,-5
  - target: JumpViewUI.SystemItemListViewItem > Grid#LayoutRoot, JumpViewUI.JumpListListViewItem > Grid#LayoutRoot, JumpViewUI.JumpListCategoryHeaderControl > Grid
    styles:
      - Transitions:=<TransitionCollection><EntranceThemeTransition IsStaggeringEnabled="False" FromHorizontalOffset="-30" FromVerticalOffset="20" /></TransitionCollection>
      - // Win+X-style slide-in for all Jump List items (recent/tasks + app/pin/close)
  - target: JumpViewUI.SystemItemListViewItem > Grid#LayoutRoot@CommonStates > Border#BackgroundBorder
    styles:
      - CornerRadius=12
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.8" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for system Jump List items (app name, pin/unpin, close window)
  - target: JumpViewUI.JumpListListViewItem > Grid#LayoutRoot@CommonStates > Border#BackgroundBorder
    styles:
      - CornerRadius=12
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.8" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for Jump List items (recent files, tasks)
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
  - target: MenuFlyoutItem > Grid#LayoutRoot@CommonStates
    styles:
      - CornerRadius=15
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.8" />
      - Background@Disabled:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for normal right-click / context menu options
  - target: MenuFlyoutSubItem > Grid#LayoutRoot@CommonStates
    styles:
      - CornerRadius=15
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.8" />
      - Background@SubMenuOpened:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Disabled:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for expandable submenu options
  - target: ToggleMenuFlyoutItem > Grid#LayoutRoot@CommonStates
    styles:
      - CornerRadius=15
      - BackgroundTransition:=<BrushTransition Duration="0:0:0.15" />
      - Background:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@Normal:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - Background@PointerOver:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.65" />
      - Background@Pressed:=<SolidColorBrush Color="{ThemeResource AccentColor}" Opacity="0.8" />
      - Background@Disabled:=<SolidColorBrush Color="#00808080" Opacity="0.65" />
      - RenderTransformOrigin=0.5,0.5
      - RenderTransform:=<ScaleTransform ScaleX="1.0" ScaleY="1.0" />
      - RenderTransform@PointerOver:=<ScaleTransform ScaleX="1.015" ScaleY="1.015" />
      - RenderTransform@Pressed:=<ScaleTransform ScaleX="0.98" ScaleY="0.98" />
      - // Hover highlight pill for toggle right-click options
  - target: ActionCenter.SeeMoreLessView#SeeMoreLessViewInstance > Button#SeeMoreLessButton > ContentPresenter#ContentPresenter
    styles:
      - CornerRadius=10
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource NotificationCardBg}" TintSaturation="1.5" />
      - BorderBrush:=$GlassButtonBorder
      - BorderThickness:=1
  - target: Windows.UI.Xaml.Controls.ToolTip > Windows.UI.Xaml.Controls.ContentPresenter#LayoutRoot
    styles:
      - Background:=$GlassDark
      - BorderBrush:=<LinearGradientBrush StartPoint="0,0" EndPoint="0,1"><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="0.0" /><GradientStop Color="{ThemeResource ElementBorderMid}" Offset="0.17" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.27" /><GradientStop Color="{ThemeResource ButtonBorderDarkCore}" Offset="0.5" /><GradientStop Color="{ThemeResource OuterPanelBorderMid}" Offset="0.71" /><GradientStop Color="{ThemeResource ElementBorderMid}" Offset="0.83" /><GradientStop Color="{ThemeResource OuterPanelBorderTop}" Offset="1" /></LinearGradientBrush>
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
      - Background:=<WindhawkBlur BlurAmount="0" TintColor="{ThemeResource ExpandedSectionBg}" />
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
themeResourceVariables:
  - AccentColor@Dark={ThemeResource SystemAccentColorLight1}
  - AccentColor@Light={ThemeResource SystemAccentColorDark1}
  - AccentColorHover@Dark={ThemeResource SystemAccentColorLight2}
  - AccentColorHover@Light={ThemeResource SystemAccentColorDark2}
  - AccentColorPressed@Dark={ThemeResource SystemAccentColorDark1}
  - AccentColorPressed@Light={ThemeResource SystemAccentColorDark3}
  - MainGlassBg@Dark=#200F0F0F
  - MainGlassBg@Light=#33FFFFFF
  - ControlCenterGlassBg@Dark=#1C0F0F0F
  - ControlCenterGlassBg@Light=#2BFFFFFF
  - TrayGlassBg@Dark=#50404040
  - TrayGlassBg@Light=#4DF5F5F5
  - ExpandedSectionBg@Dark=#391E1E1E
  - ExpandedSectionBg@Light=#50D3D3D3
  - ToggleOffBg@Dark=#40909090
  - ToggleOffBg@Light=#2E787880
  - ActionCenterButtonBg@Dark=#40303030
  - ActionCenterButtonBg@Light=#47FFFFFF
  - ToastButtonBg@Dark=#50303030
  - ToastButtonBg@Light=#52FFFFFF
  - NotificationCardButtonBg@Dark=#30D3D3D3
  - NotificationCardButtonBg@Light=#38787880
  - PillButtonBg@Dark=#49D3D3D3
  - PillButtonBg@Light=#40EBEBF0
  - DndButtonNormalBg@Dark=#50C3C3C3
  - DndButtonNormalBg@Light=#45E5E5EA
  - ClearAllDisabledBg@Dark=#25D3D3D3
  - ClearAllDisabledBg@Light=#1F787880
  - NotificationGroupHeaderBg@Dark=#4ABFBFBF
  - NotificationGroupHeaderBg@Light=#52F5F5F5
  - NotificationCardBg@Dark=#80303030
  - NotificationCardBg@Light=#7AFFFFFF
  - ReplyBoxBg@Dark=#40303030
  - ReplyBoxBg@Light=#66FFFFFF
  - ReplyBoxBgHover@Dark=#50404040
  - ReplyBoxBgHover@Light=#80FFFFFF
  - ReplyBoxBgFocused@Dark=#60202020
  - ReplyBoxBgFocused@Light=#A6FFFFFF
  - ReplyBoxBgDisabled@Dark=#25303030
  - ReplyBoxBgDisabled@Light=#33FFFFFF
  - SliderThumbBg@Dark=#2A0F0F0F
  - SliderThumbBg@Light=#B3FFFFFF
  - MediaPillBg@Dark=#40909090
  - MediaPillBg@Light=#4DCCCCCC
  - MediaControlIconFg@Dark=#F2FFFFFF
  - MediaControlIconFg@Light=#E6141414
  - MediaPlayBtnBg@Dark=#F0EAE6F0
  - MediaPlayBtnBg@Light=#E61C1C1E
  - MediaPlayBtnBgHover@Dark=#FFFFFFFF
  - MediaPlayBtnBgHover@Light=#FF2C2C2E
  - MediaPlayBtnBgPressed@Dark=#D9DCD6E0
  - MediaPlayBtnBgPressed@Light=#FF000000
  - MediaPlayBtnFg@Dark=#FF141414
  - MediaPlayBtnFg@Light=#FFFFFFFF
  - FlyoutBorderEdge@Dark=#50808080
  - FlyoutBorderEdge@Light=#A6FFFFFF
  - ElementBorderMid@Dark=#50606060
  - ElementBorderMid@Light=#1F3C3C43
  - OuterPanelBorderTop@Dark=#70D3D3D3
  - OuterPanelBorderTop@Light=#CCFFFFFF
  - OuterPanelBorderMid@Dark=#50404040
  - OuterPanelBorderMid@Light=#1C000000
  - OuterPanelBorderBottom@Dark=#653A3A3A
  - OuterPanelBorderBottom@Light=#29000000
  - ButtonBorderBrightEdge@Dark=#90FFFFFF
  - ButtonBorderBrightEdge@Light=#D9FFFFFF
  - ButtonBorderSoftEdge@Dark=#49D3D3D3
  - ButtonBorderSoftEdge@Light=#99FFFFFF
  - ButtonBorderMid@Dark=#50252525
  - ButtonBorderMid@Light=#1A3C3C43
  - ButtonBorderDarkCore@Dark=#60191919
  - ButtonBorderDarkCore@Light=#24000000
  - TopGlassSheenBright@Dark=#25D3D3D3
  - TopGlassSheenBright@Light=#59FFFFFF
  - TopGlassSheenSoft@Dark=#12A0A0A0
  - TopGlassSheenSoft@Light=#24FFFFFF
```
</details>
