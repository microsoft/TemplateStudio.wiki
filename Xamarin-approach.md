## Projects Diagram:
<p align="center">
<img src ="https://user-images.githubusercontent.com/12777039/34765323-716a4f40-f5f1-11e7-8f3c-c8697435cc29.png" />
</p>

This structure allows us to share code between a Xamarin app and a native UWP app. We have a Shared project (WtsXamarinUWP.Core) that contains the common helpers, services, and models for the supported platforms.

We also have another Shared Project (WtsXamarinUWP.Mobile) for code sharing between iOS and Android platforms (mobile apps).

We use the Shared project in the current implementation on the recommendation of the Xamarin team and will make it easier for us to migrate to the Net Standard platform in the future.

The most important advantage in this approach is that the UWP client application can leverage all the native UWP platform features without any limitation as well as shares the main services, models and helpers with the mobile apps. In the same sense, mobile apps (Xamarin Forms) share will reuse the core elements and will share views and presentation logic among iOS and Android. Another advantage would appear in a mid-term period considering that the UWP templates created to fit within this approach can be shared with the non-Xamarin part of WTS.   

As a drawback for this approach to mention that the solution code will be a bit more complex than having separated applications for mobile and desktop (trying to use inheritance to reduce code duplication would lead to more complexity) and some code for the views (for sure in simple views) will need to be duplicated among Uwp native app and the mobile shared project.

A sample PoC with this approach can be found [here](https://github.com/Microsoft/WindowsTemplateStudio/tree/xamarin-infra/poc/WtsXamarinUWP)

## Projects Details:
| Project | Project Type | Description
| --- | --- | --- |
| **WtsXamarinUWP.Core** | Net Standard | Common code shared among UWP Native and Xamarin |
| **WtsXamarinUWP.Mobile** | Net Standard | Contains code shared by mobile projects (iOS and Android). Will handle the app initialization and activation for Xamarin projects |
| **WtsXamarinUWP.iOS** | Xamarin | Specific implementations for iOS under Xamarin forms |
| **WtsXamarinUWP.Android** | Xamarin | Specific implementations for Android under Xamarin forms |
| **WtsXamarinUWP.UWP** | UWP | Native UWP implementations |


#### Core project detail:
| Namespace | Main Responsibility
| --- | --- |
| Helpers | Common helpers for the app (Observable, Json, Singleton…) |
| Models | Common models for the app (base clases or abstract classes if required) |
| Services | Common services for the app (interfaces or abstract classes if required) (i.e. Data Access) |
|...|


#### Mobile project detail:
| Namespace | Main Responsibility
| --- | --- |
| Controls | Xamarin custom users controls |
| Models | Shared models among mobile projects (if required) |
| Services | Specific service implementations among mobile projects (if required) - for example: Storage implementation based on Xamarin |
| ViewModels | Specialized view models shared between iOS and Android |
| Views | Views (Xamarin forms based) shared between iOS and Android |
|...|


#### iOS project detail:
| Namespace | Main Responsibility
| --- | --- |
| Services | Specific or concrete implementations of services for iOS (if required) |
|...|


#### Android project detail:
| Namespace | Main Responsibility
| --- | --- |
| Services | Specific or concrete implementations of services for Android (if required) |
|...|


#### UWP project detail:
| Namespace | Main Responsibility
| --- | --- |
| Activation| Activation handling for UWP app |
| Controls | UWP custom users controls |
| Helpers | Specific or concrete implementations of models for UWP (if required) |
| Services | Specific or concrete implementations of services for UWP (if required) |
| ViewModels | Specializations for ViewModels in UWP |
| Strings | Localized resource files |
| Views | Specializations for Views in UWP |
|...|
