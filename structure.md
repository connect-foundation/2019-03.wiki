[api 서버 참고 자료](https://github.com/aichbauer/express-graphql-boilerplate)

```bash
│  .eslintrc
│  .gitignore
│  .prettierrc
│  package-lock.json
│  package.json
│  README.md
│
├─api
│  │  api.js
│  │
│  ├─controllers
│  │
│  ├─graphql
│  │  │  index.js
│  │  │
│  │  ├─inputTypes
│  │  │      index.js
│  │  │      UserInputType.js
│  │  │
│  │  ├─mutations
│  │  │      index.js
│  │  │      NoteMutation.js
│  │  │      UserMutation.js
│  │  │
│  │  ├─queries
│  │  │      index.js
│  │  │      NoteQuery.js
│  │  │      UserQuery.js
│  │  │
│  │  └─types
│  │          index.js
│  │          NoteType.js
│  │          UserType.js
│  │
│  └─models
│         index.js
│         Note.js
│         User.js
│
├─config
│  │  connection.js
│  │  database.js
│  │  index.js
│  │
│  └─routes
│          privateRoutes.js
│          publicRoutes.js
│
├─db
│      .gitkeep
│
└─test
```

[react 서버 참고 자료](https://github.com/react-boilerplate/react-boilerplate)
```bash
│  .htaccess
│  .nginx.conf
│  app.js
│  configureStore.js
│  global-styles.js
│  i18n.js
│  index.html
│  reducers.js
│
├─components
│  ├─A
│  │  │  index.js
│  │  │
│  │  └─tests
│  │          index.test.js
│  │
│  ├─Button
│  │  │  A.js
│  │  │  buttonStyles.js
│  │  │  index.js
│  │  │  StyledButton.js
│  │  │  Wrapper.js
│  │  │
│  │  └─tests
│  │          A.test.js
│  │          index.test.js
│  │          StyledButton.test.js
│  │          Wrapper.test.js
│  │
│  ├─Footer
│  │  │  index.js
│  │  │  messages.js
│  │  │  Wrapper.js
│  │  │
│  │  └─tests
│  │      │  index.test.js
│  │      │  Wrapper.test.js
│  │      │
│  │      └─__snapshots__
│  │              index.test.js.snap
│  │
│  ├─H1
│  │  │  index.js
│  │  │
│  │  └─tests
│  │          index.test.js
│  │
│  ├─H2
│  │  │  index.js
│  │  │
│  │  └─tests
│  │          index.test.js
│  │
│  ├─H3
│  │  │  index.js
│  │  │
│  │  └─tests
│  │          index.test.js
│  │
│  ├─Header
│  │  │  A.js
│  │  │  banner.jpg
│  │  │  HeaderLink.js
│  │  │  Img.js
│  │  │  index.js
│  │  │  messages.js
│  │  │  NavBar.js
│  │  │
│  │  └─tests
│  │      │  A.test.js
│  │      │  Img.test.js
│  │      │  index.test.js
│  │      │
│  │      └─__snapshots__
│  │              A.test.js.snap
│  │              Img.test.js.snap
│  │              index.test.js.snap
│  │
│  ├─Img
│  │  │  index.js
│  │  │
│  │  └─tests
│  │          index.test.js
│  │
│  ├─IssueIcon
│  │  │  index.js
│  │  │
│  │  └─tests
│  │          index.test.js
│  │
│  ├─List
│  │  │  index.js
│  │  │  Ul.js
│  │  │  Wrapper.js
│  │  │
│  │  └─tests
│  │          index.test.js
│  │          Ul.test.js
│  │          Wrapper.test.js
│  │
│  ├─ListItem
│  │  │  index.js
│  │  │  Item.js
│  │  │  Wrapper.js
│  │  │
│  │  └─tests
│  │          index.test.js
│  │          Item.test.js
│  │          Wrapper.test.js
│  │
│  ├─LoadingIndicator
│  │  │  Circle.js
│  │  │  index.js
│  │  │  Wrapper.js
│  │  │
│  │  └─tests
│  │      │  Circle.test.js
│  │      │  index.test.js
│  │      │  Wrapper.test.js
│  │      │
│  │      └─__snapshots__
│  │              index.test.js.snap
│  │
│  ├─ReposList
│  │  │  index.js
│  │  │
│  │  └─tests
│  │      │  index.test.js
│  │      │
│  │      └─__snapshots__
│  │              index.test.js.snap
│  │
│  ├─Toggle
│  │  │  index.js
│  │  │  Select.js
│  │  │
│  │  └─tests
│  │      │  index.test.js
│  │      │  Select.test.js
│  │      │
│  │      └─__snapshots__
│  │              index.test.js.snap
│  │
│  └─ToggleOption
│      │  index.js
│      │
│      └─tests
│          │  index.test.js
│          │
│          └─__snapshots__
│                  index.test.js.snap
│
├─containers
│  ├─App
│  │  │  actions.js
│  │  │  constants.js
│  │  │  index.js
│  │  │  reducer.js
│  │  │  selectors.js
│  │  │
│  │  └─tests
│  │      │  actions.test.js
│  │      │  index.test.js
│  │      │  reducer.test.js
│  │      │  selectors.test.js
│  │      │
│  │      └─__snapshots__
│  │              index.test.js.snap
│  │
│  ├─FeaturePage
│  │  │  index.js
│  │  │  List.js
│  │  │  ListItem.js
│  │  │  ListItemTitle.js
│  │  │  Loadable.js
│  │  │  messages.js
│  │  │
│  │  └─tests
│  │      │  index.test.js
│  │      │  List.test.js
│  │      │  ListItem.test.js
│  │      │  ListItemTitle.test.js
│  │      │
│  │      └─__snapshots__
│  │              index.test.js.snap
│  │
│  ├─HomePage
│  │  │  actions.js
│  │  │  AtPrefix.js
│  │  │  CenteredSection.js
│  │  │  constants.js
│  │  │  Form.js
│  │  │  index.js
│  │  │  Input.js
│  │  │  Loadable.js
│  │  │  messages.js
│  │  │  reducer.js
│  │  │  saga.js
│  │  │  Section.js
│  │  │  selectors.js
│  │  │
│  │  └─tests
│  │      │  actions.test.js
│  │      │  AtPrefix.test.js
│  │      │  CenteredSection.test.js
│  │      │  Form.test.js
│  │      │  index.test.js
│  │      │  Input.test.js
│  │      │  reducer.test.js
│  │      │  saga.test.js
│  │      │  Section.test.js
│  │      │  selectors.test.js
│  │      │
│  │      └─__snapshots__
│  │              index.test.js.snap
│  │              saga.test.js.snap
│  │
│  ├─LanguageProvider
│  │  │  actions.js
│  │  │  constants.js
│  │  │  index.js
│  │  │  reducer.js
│  │  │  selectors.js
│  │  │
│  │  └─tests
│  │          actions.test.js
│  │          index.test.js
│  │          reducer.test.js
│  │          selectors.test.js
│  │
│  ├─LocaleToggle
│  │  │  index.js
│  │  │  messages.js
│  │  │  Wrapper.js
│  │  │
│  │  └─tests
│  │      │  index.test.js
│  │      │  Wrapper.test.js
│  │      │
│  │      └─__snapshots__
│  │              index.test.js.snap
│  │
│  ├─NotFoundPage
│  │  │  index.js
│  │  │  Loadable.js
│  │  │  messages.js
│  │  │
│  │  └─tests
│  │          index.test.js
│  │
│  └─RepoListItem
│      │  index.js
│      │  IssueIcon.js
│      │  IssueLink.js
│      │  RepoLink.js
│      │  Wrapper.js
│      │
│      └─tests
│          │  index.test.js
│          │  IssueIcon.test.js
│          │  IssueLink.test.js
│          │  RepoLink.test.js
│          │  Wrapper.test.js
│          │
│          └─__snapshots__
│                  index.test.js.snap
│                  IssueIcon.test.js.snap
│                  IssueLink.test.js.snap
│                  RepoLink.test.js.snap
│
├─images
│      favicon.ico
│      icon-512x512.png
│
├─tests
│      i18n.test.js
│      store.test.js
│
├─translations
│      de.json
│      en.json
│
└─utils
    │  checkStore.js
    │  constants.js
    │  history.js
    │  injectReducer.js
    │  injectSaga.js
    │  loadable.js
    │  reducerInjectors.js
    │  request.js
    │  sagaInjectors.js
    │
    └─tests
            checkStore.test.js
            injectReducer.test.js
            injectSaga.test.js
            reducerInjectors.test.js
            request.test.js
            sagaInjectors.test.js
```