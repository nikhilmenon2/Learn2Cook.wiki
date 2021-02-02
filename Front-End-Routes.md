# `GET /user/new`
* form method and action: `POST /user/new`

# `POST /user/new`
* create new user
* log user in
* redirect to `/`


# `GET /login`
* form method and action `POST /login`

# `POST /login`
* log user in
* redirect to `/`


# `POST /recipes`
* create new recipes
* redirect to `recipes/recipeId` (where recipeId = newly created post)

# `GET /recipes/:id/edit`
* form method and action `POST /recipes/:id/edit`

# `POST /recipes/:id/edit`
* update specific post
* redirect to `/recipes/recipesId`

