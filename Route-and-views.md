These are some orientative tables with the app routes and views structure.

- Route: name of route in `pages/folder`
- Path:  path where this page is being render
- View: component rendered by the page
- View path: path where the view component lives

## User routes

| Route | Path | View | View path |
| --- | --- | --- | --- |
| Sign up | `/register` | `<SignUpView/>` | `/src/containers/views/public/SignUp` |
| Sign in | `/login` | `<SignInView/>` | `/src/containers/views/public/SignIn`
| Change password | `/change-password` | `<ChangePasswordView/>` | `/src/containers/views/public/ChangePassword` |
| Recover password | `/recover-password` | `<RecoverPasswordView/>` | `/src/containers/views/public/RecoverPassword` |
| Profile | `/profile`| `<ProfileView/>`| `/src/containers/views/Profile` |

## Resources
| Route | Path | View | View path |
| --- | --- | --- | --- |
| Home | `/`| `<MyResourcesView/>`| `/src/containers/views/MyResources` |
| Resource edit | `/resource/[id]/edit` | `<MyResourceDetailsView/>` | `/src/containers/views/MyResources/Details` |
| New resource | `/resource/new` | `<MyResourceDetailsView/>` | `/src/containers/views/MyResources/Details` |

## Reservation
| Route | Path | View | View path |
| --- | --- | --- | --- |
| Resources by user | `/[username]` | `<ResourceReservationView/>` | `/src/containers/views/public/ResourceReservation` |
| Reservation | `/[username]/[id]` | `<ReservedSlotView/>` | `/src/containers/views/public/ReservedSlot` |