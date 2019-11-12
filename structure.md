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
│  │  index.js
│  │
│  ├─Button
│  │  index.js
│  │
│  ├─Img
│  │
│  │  index.js
│  │
│  ├─List
│  │  index.js
│  │
│  ├─ListItem
│  │  index.js
│
├─containers
│  ├─App
│  │  index.js
│  │   
│  ├─HomePage
│  │  index.js
│
├─images
│      favicon.ico
│      icon-512x512.png
│
│
└─utils
       checkStore.js
       constants.js
```