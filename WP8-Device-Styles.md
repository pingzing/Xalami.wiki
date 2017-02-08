# WP8 Device Styles
In Xamarin Forms versions before 2.3.5, Windows Phone 8.1 RT a.k.a. Windows Phone Store Apps do not render most Xamarin [Device Styles](https://developer.xamarin.com/guides/xamarin-forms/user-interface/styles/device/) correctly. Out of the box, the following Device Styles render incorrectly:
 - ListItemTextStyle
 - ListItemDetailTextStyle
 - CaptionStyle
 - BodyStyle

As a workaround, several replacement styles are included in Xalami's `App.xaml`:
 - FixedListItemTextStyle
 - FixedListItemDetailTextStyle
 - FixedCaptionStyle
 - FixedBodyStyle

These styles are then filled at runtime in `App.xaml.cs`. If you wish to create any styles that derive from these "fixed" styles, you can define those in `Styles/FixedStyleDescendants.xaml`, and those styles will be merged into the global ResourceDictionary at runtime.

To reference any of the "Fixed" styles, you would reference them like any other StaticResource:

```XAML
<Label Text="Some Text"
       Style="{StaticResource FixedBodyStyle}"/>
```

Note that the Xamarin TitleStyle and SubtitleStyle still render correctly, and should be referenced as DynamicResources, like so:

 ```XAML
<Label Text="Some Title Text"
       Style="{DynamicResource TitleStyle}"/>
```