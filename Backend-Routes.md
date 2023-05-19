## Recipes

### Get all Recipes
* GET /api/recipes

### Create a Recipe
* POST /api/recipes

### Get details about a Recipe
* GET /api/recipes/<int:recipe_id>

### Edit a Recipe
* PUT /api/recipes/<int:recipe_id>

### Delete a Recipe
* DELETE /api/recipes/<int:recipe_id>

## Comments

### Get all comments on a recipe
* GET /api/recipes/<int:recipe_id>/comments

### Make a comment on a recipe
* POST /api/recipes/<int:recipe_id>/comments

### Edit or Delete a recipe comment
* PUT /api/comments/<int:comment_id>
* DELETE /api/comments/<int:comment_id>

## Like a recipe or Follow a user

### Like/Unlike a recipe or get liked recipes
* GET /api/recipes/likes
* POST /api/recipes/<int:recipe_id>/likes
* DELETE /api/recipes/<int:recipe_id>/likes


### Follow/Unfollow a user or get followed users
* GET /api/users/follows
* POST /api/users/<int:user_id>/follows
* DELETE /api/users/<int:user_id>/follows



(GET a users profile)