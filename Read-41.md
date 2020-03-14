# React Native Ecosystem

In case if you don’t know this, navigation in react native is considered a difficult feat on React native. What a lot of people don’t know is that there literally hundreds of solutions available to implement navigation in React native.

I am listing here the default and other high performing navigation solutions.

React native itself provides us with 3 navigational solutions:

Navigator
NavigatorIOS
NavigationExperimental
Note: NavigationExperimental has long been deprecated.

Javascript based implementation modules for Navigation in React Native
As opposed to NavigatiorIOS or any other natively written module, javascript based modules are completely written in Javascript. To build a truly cross-platform application using a high-performance javascript based module makes a lot more sense.  Some of the most popular modules in this category are:

React Navigation
Currently one of the most widely used navigation library in React native apps, React Navigation is an improved version of React  Native Navigator, Navigator Experimental, and Ex-navigation.

React Native Router Flux
One has to love RNRF (React Native Router Flux)! The reason why I am saying that is “simple”. I mean, literally “simple”! RNRF separates navigational logic from the app’s UI. If you aren’t using Redux in your app, you would be forced to follow architectural antipatterns by mixing UI and your business logic.

RNRF not only simplifies but, it also brings amazing navigational experiences as well.

Newer versions of React Native Router Flux are built with React Navigation. It is a robust library written in Javascript which is still widely used by many developers.

Native implementation modules for Navigation in React Native
Re-route Native
Written in Reason, Re-route native is another navigational library developed by Callstack developers. According to Mike Grabowski (CTO at Callstack), the main inspiration of the library was taken from React Navigation. It has a full-typed interface which will ensure that you will not misspell any props. Moreover, it supports native gestures by default so that you don’t have to do heavy grunt work on javascript thread for implementing the same. Animations supported by Re-route native completely runs on declarative Animated API so that you can override your app’s screens in and out transitions.

Native-navigation
Devs at Airbnb wrote native-navigation to provide a ‘native’ component for navigation in React native. Built on top of iOS and Android, it provides a native-like experience for to your apps. If you are building a react native app, do consider Native-navigation as one of the possible solution to your navigation woes. If you have a decent experience of working with any of the native platforms (iOS, Android), you would find this library amazing to work and build with.

Wix Navigation or React Native navigation
Wix navigation is another promising navigational component when it comes in giving towards building native navigational experience within React Native based apps. On the top of that, Wix Navigation also comes with an optional support for Redux out of the box. With Having provided with Redux integration and support, Wix React Native Navigation allows developers to seamlessly integrate navigational or manage routing state of their overall application.

React Router Navigation
React Router Navigation focuses on keeping you focused on the components and add mobile navigation on top of it. It also deeply supports material design guidelines for you to build your app with a true native android navigational experience.

Other Navigation Modules for React Native
React Native Scrollable TabView (Android Only)
React Native Scrollable TabView is an amazing component for implementing navigation in Android. It was initially started by Brent Vatne and now is maintained by Eugene Sokovikov.

React Native Animated Tabs
React Native Animated tabs is helpful in the implementation of Navigation between tabs in your React Native apps.
