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
│  │     index.js
│  │     messages.js
│  │     Wrapper.js
│  │   
│  │
│  ├─H1
│  │     index.js
│  │
│  ├─Header
│  │     A.js
│  │     Img.js
│  │     index.js
│  │     messages.js
│  │     NavBar.js
│  │   
│  │
│  ├─Img
│  │     index.js
│  │   
│  │
│  ├─IssueIcon
│  │     index.js
│  │   
│  │
│  ├─List
│  │  │  index.js
│  │  │  Ul.js
│  │  │  Wrapper.js
│  │  │
│  │
│  ├─ListItem
│  │  │  index.js
│  │  │  Item.js
│  │  │  Wrapper.js
│  │  │
│  │
│  ├─LoadingIndicator
│  │  │  Circle.js
│  │  │  index.js
│  │  │  Wrapper.js
│  │  │
│  │
│  ├─ReposList
│  │  │  index.js
│  │  │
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
│
├─containers
│  ├─App
│  │  │  actions.js
│  │  │  constants.js
│  │  │  index.js
│  │  │  reducer.js
│  │  │  selectors.js
│  │  │
│  │
│  ├─FeaturePage
│  │  │  index.js
│  │  │  List.js
│  │  │  ListItem.js
│  │  │  ListItemTitle.js
│  │  │  Loadable.js
│  │  │  messages.js
│  │  │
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
│  │
│  ├─LanguageProvider
│  │  │  actions.js
│  │  │  constants.js
│  │  │  index.js
│  │  │  reducer.js
│  │  │  selectors.js
│  │  │
│  │
│  ├─LocaleToggle
│  │  │  index.js
│  │  │  messages.js
│  │  │  Wrapper.js
│  │  │
│  │
│  ├─NotFoundPage
│  │  │  index.js
│  │  │  Loadable.js
│  │  │  messages.js
│  │  │
│  │
│  └─RepoListItem
│      │  index.js
│      │  IssueIcon.js
│      │  IssueLink.js
│      │  RepoLink.js
│      │  Wrapper.js
│      │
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
```