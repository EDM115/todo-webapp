# `todo-webapp`
A Vue/Vuetify to-do app from the R4.A.10 coursework. It lets you create tasks with a description, start/end dates, status, and priority, then display them as cards, edit them, delete them one by one, or wipe the whole list.  
The app is fully local : tasks are stored in `localStorage` through a Pinia store, with UUIDs generated when tasks are created. The UI has a nice little "mobile app" feel thanks to Vuetify floating action buttons : `+` on the bottom right to add a task, and a filter speed-dial on the bottom left for date, priority, status, or reset.  
There are a few fun classroom-project quirks : task display waits behind a short skeleton-loader delay, filters affect a separate `filteredTasks` list, and everything is kept client-side instead of using an API or database. Simple, but pretty complete for a TP.
```bash
npm install
npm run dev
```
The Vite dev server is configured on [localhost:3210](http://localhost:3210). You can also build or preview it with the usual scripts :
```bash
npm run build
npm run preview
```
