1. réteg: projekt váza: könyvtárak létrehozása, csomagok letöltése, git-github-gitignore,
.env

2. réteg: adatbázis létrehozása (xampp) (sql-createdb), config/index.js db/sequelize.js

3. réteg: model (user model), db:sync, db:seed

4. réteg: repositories + teszt user.repository.js + node test parancs

5. réteg: service réteg: utils -> AppError, service -> repo függvényhívások

6. réteg: controller téteg: service hívások definiálása, json response

7. réteg: routes, app.js, server.js

8. réteg: hibakezelő mw

9. réteg: authenticate, authorotize   mw, auth.service, auth.controller,   + routes (auth, user)

10. réteg: TESZT - postman