## Projects Diagram:
<p align="center">
<img src ="https://user-images.githubusercontent.com/12777039/34729071-f9761996-f55b-11e7-8bf4-f47f395e0136.png" />
</p>

This structure allows us to share code between a Xamarin app and a native UWP app. We have a Shared project (WtsXamarinUWP.Core) that contains the common helpers, services and models for the supported platforms.

We also have another Shared Project (WtsXamarinUWP.Mobile) for code sharing between iOS and Android platforms (mobile apps).

We use the Shared project in the current implementation on the recommendation of the Xamarin team and will make it easier for us to migrate to the Net Standard platform in the future.

## Projects Details:
| Project | Project Type | Description
| --- | --- | --- |
| **WtsXamarinUWP.Core** | Shared | Common code shared among UWP Native and Xamarin |
| **WtsXamarinUWP.Mobile** | Shared | Contains code shared by mobile projects (iOS and Android). Will handle the app initialization and activation for Xamarin projects |
| **WtsXamarinUWP.iOS** | Xamarin | Specific implementations for iOS under Xamarin forms |
| **WtsXamarinUWP.Android** | Xamarin | Specific implementations for Android under Xamarin forms |
| **WtsXamarinUWP.UWP** | UWP | Native UWP implementations |


#### Shared Core project detail:
| Namespace | Main Responsibility
| --- | --- |
| Helpers | Common helpers (Observable, Json, Singleton…) |
| Models | Common shared models (base clases or abstract classes if required) |
| Services | Common shared services (interfaces or abstract classes if required) (i.e. Data Access) |
|...|


#### Shared mobile project detail:
| Namespace | Main Responsibility
| --- | --- |
| Controls | Xamarin custom users controls |
| Models | Shared models among mobile projects (if required) |
| Services | Specific service implementations among mobile projects (if required) - in example: Storage implementation based on Xamarin |
| ViewModels | Specialized view models shared between iOS and Android |
| Views | Shared views (Xamarin forms based) shared between iOS and Android |
|...|


#### IOs project detail:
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
