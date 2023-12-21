These are some orientative tables with the app routes and views structure.

- Route: name of route in `pages/folder`
- Path:  path where this page is being render
- View: component rendered by the page
- View path: path where the view component lives

## User routes

| Route | Path | View | View path |
| --- | --- | --- | --- |
| Sign up | `/sign-up` | `<SignUpView/>` | `/src/containers/views/public/SignUp` |
| Sign in | `/sign-in` | `<SignInView/>` | `/src/containers/views/public/SignIn`
| Change password | `/change-password` | `<ChangePasswordView/>` | `/src/containers/views/public/ChangePassword` |
| Recover password | `/recover-password` | `<RecoverPasswordView/>` | `/src/containers/views/public/RecoverPassword` |
| Profile | `/profile`| `<ProfileView/>`| `/src/containers/views/public/Profile` |

## Resources
| Route | Path | View | View path |
| --- | --- | --- | --- |
| Home | `/home`| `<MyResourcesView/>`| `/src/containers/views/MyResources` |
| Resource edit | `/resource/[id]/edit` | `<MyResourcesView/>` | `/src/containers/views/MyResources/Settings` |
| New resource | `/resource/new` | `<MyResourcesView/>` | `/src/containers/views/MyResources` |
| - | `/resource/new` | `<DayAvailabilityView/>` | `/src/container/views/DayAvailability` |
| - | `resource/new` | `<DayAvailabilitySettingsView/>` | `/src/container/views/DayAvailability/Settings` |

## Reservation
| Route | Path | View | View path |
| --- | --- | --- | --- |
| Resources by user | `/user/[username]/resources` | `<ResourceReservationView/>` | `/src/containers/views/public/ResourceReservation` |
| Reservation | `/user/[username]/resources/[id]` | `<ReservedSlotView/>` | `/src/containers/views/public/ReservedSlot` |
| - | `/user/[username]/resources/[id]` | `<ReservedSlotView/>` | `/src/containers/views/public/ReservedSlot` |
| - | `/user/[username]/resources/[id]` | `<ReservedSlotView/>` | `/src/containers/views/public/ReservedSlot` |