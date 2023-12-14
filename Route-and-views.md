These are some orientative tables with the app routes and views structure.

- Route: name of route in `pages/folder`
- Path:  path where this page is being render
- View: component rendered by the page
- View path: path where the view component lives

## Guest routes

| Route | Path | View | View path |
| --- | --- | --- | --- |
| Sign in | `/sign-in` | `<SignInView/>` | `/src/containers/views/guest/SignIn` |
| Change password | `/change-password` | `<ChangePasswordView/>` | `/src/containers/views/guest/ChangePassword` |
| Recover password | `/recover-password` | `<RecoverPasswordView/>` | `/src/containers/views/guest/RecoverPassword` |