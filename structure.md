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
├─scripts
│  │  index.js
│  │
│  ├─cmds
│  │      clean.js
│  │      version.js
│  │
│  ├─options
│  │  │  index.js
│  │  │
│  │  └─version
│  │          index.js
│  │
│  ├─tasks
│  │  │  index.js
│  │  │
│  │  └─cleanProject
│  │          index.js
│  │
│  └─templates
│      └─cleanProject
│          ├─api
│          │  ├─controllers
│          │  │      index.js
│          │  │
│          │  ├─graphql
│          │  │  │  index.js
│          │  │  │
│          │  │  ├─mutations
│          │  │  │      index.js
│          │  │  │
│          │  │  ├─queries
│          │  │  │      index.js
│          │  │  │
│          │  │  └─types
│          │  │          index.js
│          │  │
│          │  └─models
│          │          index.js
│          │
│          └─config
│              └─routes
│                      privateRoutes.js
│                      publicRoutes.js
│
└─test
```