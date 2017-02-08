# XAML Markup Extensions
Xalami includes two XAML markup extensions to help make life a little easier.

## The ImageExtension
This allows you to refer to an image just by it's pathname in XAML markup without including any of the .scale.100, @2x or /hi-dpi/ extras.

By default, this extension looks in the following places for images:


|Platform|Location|
|--------|--------|
|Android|The /Resources/drawable folders. The correct DPI-image will be fetched automatically.|
|iOS|The /Resources folder. The correct resolution will be fetched automatically.|
|Windows|The /Assets folder. The correct scale will be fetched automatically.|

### Using the Extension
First, you need to import the extension's namespace at the top of your XAML file. Then, anywhere you use it, you just prefix it with the namespace alias, like so:

```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:Xalami.Views"
             x:Class="Xalami.Views.MainPage"
             xmlns:ext="clr-namespace:Xalami.XamlExtensions">

    <Image Source="{ext:ImageExtension your_image.png}"/> 
```

This would find any of the following, based on the device's current resolution:

|Platform|Actual assets|
|--------|-------------|
|Android| <ul><li>/Resources/drawable/your_image.png</li><li>/Resources/drawable-hdpi/your_image.png</li></ul> |
|iOS| <ul><li>/Resources/your_image.png</li><li>/Resources/your_image@2x.png</li></ul> |
|Windows| <ul><li>/Assets/your_image.png</li><li>/Assets/your_image.scale-200.png</li></ul> |


Note that Android imposes a number of restrictions on naming assets, so naming all your assets in `lowercase_only_snake_case` is recommended.

## The LocalizeExtension
This allows you to easily refer to a string by its key from your localized string resources in XAML markup.

### Using the extension
First, you need to import the extension's namespace at the top of your XAML file. Then, anywhere you use it, you just prefix it with the namespace alias, like so:

```XAML
<ContentPage xmlns="http://xamarin.com/schemas/2014/forms"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             xmlns:local="clr-namespace:Xalami.Views"
             x:Class="Xalami.Views.MainPage"
             xmlns:ext="clr-namespace:Xalami.XamlExtensions">

    <Label Text="{ext:LocalizeExtension YourStringKey}"/> 
```

If an element with the given key exists in your localized string resources, it will be returned. If it does not exist, behavior differs slightly depending on whether or not the DEBUG symbol is defined.
* If DEBUG is defined, an ArgumentException will be thrown.
* If DEBUG is _not_ defined, the name of the key with a `#` prepended will be returned. So if your key is "YourStringKey", the returned value will be `#YourStringKey`.