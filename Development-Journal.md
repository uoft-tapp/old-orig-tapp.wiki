### Rails server hangs on certain HTTP requests

This may occur with HTTP requests that contain `"Content-Type": "application/json"` in the header but have no request body (eg. GET requests). The server is [configured](https://github.com/uoft-tapp/tapp/blob/master/config/puma.rb#L7) to allow multithreading. However, when parsing more than one of these requests (on multiple threads), deadlocking causes the server to hang. This issue has been [submitted](https://github.com/rails/rails/issues/29693) by @freeatnet. 

This can be prevented by removing the `Content-Type` header field.

### React warnings

#### Navbar

~~The following warning messages (or equivalent) are expected:~~
```
Warning: validateDOMNesting(...): <a> cannot appear as a descendant of <a>. See Auth > MenuItem > SafeAnchor > a > ... > Link > a.

Warning: validateDOMNesting(...): <a> cannot appear as a descendant of <a>. See ViewTabs > NavItem > SafeAnchor > a > ... > Link > a.
```
~~This is caused by nesting React Router `Link` components inside React Bootstrap `NavItem` components (eg. <https://github.com/uoft-tapp/tapp/blob/master/app/javascript/app/components/navbar.js#L66>).~~

~~The `NavItem` component is rendered as an anchor `<a>` inside a list item `<li>`. The `Link` component is rendered inside this anchor as another anchor.~~

~~Given that this issue occurs because of the structure of library React components, it would be resolvable by rewriting the `Navbar` component without the use of React Bootstrap `NavItem` components. Otherwise, the warnings are expected and should be ignored.~~

This issue has now been resolved by rewriting the `Navbar` component without using React Bootstrap `NavItem` components.

### Navbar tab styling doesn't change when a tab is 'active'

The current [Navbar](https://github.com/uoft-tapp/tapp/blob/master/app/javascript/app/components/navbar.js#L65) component code is repetitive and could be refactored by creating a custom component that contains a `NavItem` and its contents. However, the React Bootstrap `Navbar` `activeKey` system, which appropriately styles a `NavItem` with the `active` prop, applies the `active` prop to its immediate children. If its immediate children are not `NavItem` components (eg. if they are custom React components that contain `NavItem`s), `active` will not be applied intelligently and the expected tab styling will not occur.

### [`App`](https://github.com/uoft-tapp/tapp/blob/master/app/javascript/packs/app.js#L39) uses `React.Component.forceUpdate()`

The state of the `App` component does not change when the `appState` object changes, given that we do not set its state. We pass in `appState` as a prop to the component rendered by `App`, but React does not detect changes in the `_data` container in `appState` when it is used as a prop. Thus, we use `forceUpdate()` to force React to re-render App (and the rest of the React DOM) when we detect that `appState` has changed. This may be an unideal solution if  you believe that `forceUpdate()` should only be used to override React's "normal" way of doing things.

An alternative would be to set `appState` to be part of the state of `App`, and to update it when we detect that `appState` has changed. The use of `setState()` should cause React to re-render this component and its children.

### AppState structure

One of the overarching principles of our app front-end is statelessness: our React components render and re-render based on the props they are passed, but maintain no internal state. This makes the components simple to test and reduces their complexity. The components are all passed a copy of a central state component (in a Redux-like model) which we call appState.

appState is a container for 3 types of information:
1. Data from our app's backend (eg. the list of applicants)
2. State information associated with our view components (eg. which navbar tab is currently selected)
3. Functions for getting and setting (1) and (2)