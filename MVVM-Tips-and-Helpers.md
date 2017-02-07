# MVVM Helpers
Xalami contains a number of resources to help with an MVVM-based architecture. The Navigation Service and ViewModel Locator are already covered on their own pages. This page will contain everything else!

## The INavigable Interface
Any ViewModel implementing this interface will have `Activated()` called when the Xalami Navigation Service navigates to it, and `Deactivated()` called when the Navigation Service navigates away.

## NavigableViewModelBase
It's a good idea to make all of your ViewModels that are associated with a Page inherit from this class.

The `NavigableViewModelBase` inherits from MVVM Light's `ViewModelBase`, implements Xalami's `INavigable`, and provides a `Parameter` property of type `object`, to be used for passing in navigation parameters. Parameter passing is described in detail on the Navigation Service page.

## The NavigationHost
A thin wrapper around Xamarin's NavigationPage. Underlies the Navigation Service.

This class contains all the plumbing for handling actual navigation, controlling whether or not the user can go back, and firing `Activated()` and `Deactivated()` methods.

## Setting your Pages' BindingContext
Supposing you've set your ViewModel Locator up correctly, you'll want to make sure that each page obtains a backing ViewModel for its BindingContext. In deference to being lightweight, Xalami doesn't include any kind of automatic ViewModel resolution mechanism. You're free to create your own, but in many cases, something as simple as below will work:

MainPage.cs:
```C#
using Microsoft.Practices.ServiceLocation;

//namespace declaration, more usings, etc

public MainPage()
{
    this.BindingContext = ServiceLocator.Current.GetInstance<MainViewModel>();
}
```