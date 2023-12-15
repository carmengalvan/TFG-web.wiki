These are some orientative tables with the app routes and views structure.

- Route: name of route in `pages/folder`
- Path:  path where this page is being render
- View: component rendered by the page
- View path: path where the view component lives

## User routes

| Route | Path | View | View path |
| --- | --- | --- | --- |
| Sign in | `/sign-in` | `<SignInView/>` | `/src/containers/views/guest/SignIn` |
| Change password | `/change-password` | `<ChangePasswordView/>` | `/src/containers/views/guest/ChangePassword` |
| Recover password | `/recover-password` | `<RecoverPasswordView/>` | `/src/containers/views/guest/RecoverPassword` |
| Profile | `/profile`| `<ProfileView/>`| `/src/containers/views/guest/Profile` |
| Profile settings | `/profile/settings` | `<ProfileSettingsView/>` | `/src/containers/views/guest/Settings` |
| Logout | `/logout` | `<LogoutView/>` | `/src/containers/views/guest/Logout` |

## Resources
| Route | Path | View | View path |
| --- | --- | --- | --- |
| Home | `/home`| `<MyResourcesView/>`| `/src/containers/views/admin/MyResources` |
| Resource edit | `/resource/[id]/edit` | `<MyResourcesView/>` | `/src/containers/views/admin/MyResources/Settings` |
| New resource | `/resource/new` | `<ResourceView/>` | `/src/containers/views/admin/Resource` |
| - | `/resource/new/day_availability` | `<DayAvailabilityView/>` | `/src/container/views/admin/DayAvailability` |
| - | `resource/new/exceptions` | `<DayAvailabilitySettingsView/>` | `/src/container/views/admin/DayAvailability/Settings` |

## Reservation
| Route | Path | View | View path |
| --- | --- | --- | --- |
| Resources by user | `/user/[username]/resources` | `<ResourceReservationView/>` | `/src/containers/views/common/ResourceReservation` |
| Reservation | `/user/[username]/resources/[id]` | `<ReservedSlotView/>` | `/src/containers/views/common/ReservedSlot` |
| - | `/user/[username]/resources/[id]/new_slot` | `<ReservedSlotView/>` | `/src/containers/views/common/ReservedSlot` |
| - | `/user/[username]/resources/[id]/reservedSlot/[id]` | `<ReservedSlotView/>` | `/src/containers/views/common/ReservedSlot` |