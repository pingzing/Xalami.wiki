# Behaviors
Xalami includes a behavior to make hiding Labels a little more automatic.

## LabelHideWhenEmptyBehavior
This is an attached behavior that can be attached to any Label. It will automatically set the label's `IsVisible` to `false` whenever the Label's `Text` property is null, empty, or only whitespace.

### Usage

```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:Xalami.Views"
             x:Class="Xalami.Views.MainPage"
             xlns:bhvrs="clr-namespace:Xalami.Behaviors">

<Label Text="{Binding SomeStringThatMightBeEmptyOneDay}"
       bhvrs:LabelHideWhenEmptyBehavior.AttachBehavior="True"/>

</ContentPage>
```