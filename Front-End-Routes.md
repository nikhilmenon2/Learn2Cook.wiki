# `GET /user/new`
* render `signup.pug`
* form method and action: `POST /users/new`

# `POST /user/new`
* create new user
* log user in
* redirect to `/`


# `GET /login`
* render `login.pug`
* form method and action `POST /login`

# `POST /login`
* log user in
* redirect to `/`


# `POST /recipes`
* create new recipes
* redirect to `recipes/recipeId` (where recipeId = newly created post)

# `GET /recipes/:id`


# `GET /recipes/:id/edit`
* form method and action `POST /recipes/:id/edit`

# `POST /recipes/:id/edit`
* update specific post
* redirect to `/recipes/recipesId`

