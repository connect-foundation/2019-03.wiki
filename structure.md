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