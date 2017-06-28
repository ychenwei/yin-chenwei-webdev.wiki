## User to User relations

### Admin

>to other
- Admin create other user account
- Admin read other user account
- Admin update other user account
- Admin remove other user account
>to recipe
- Admin create recipe for Recipe owner
- Admin read all recipes
- Admin update recipes
- Admin remove recipes
>to comment
- Admin can remove comment
>to store profile
- Admin can remove store profile
### Gourmand

>to Gourmand
- Gourmand view other Gourmand profile
- Gourmand can follow/unfollow other Gourmand. 
>to Recipe owner
- Gourmand view recipe owner's profile
- Gourmand can follow/unfollow other Recipe owner. 
>to Ingredient seller
- Gourmand view recipe owner's profile
>to recipe
- Gourmand read recipes
- Gourmand like/unlike recipes
>to comment
- Gourmand can create comment for recipes
- Gourmand can read comment for recipes
- Gourmand can update comment for recipes
- Gourmand can remove comment for recipes
>to store profile
- Recipe owner can read store profile
### Recipe owner

>to Recipe owner
- Recipe owner view recipe owner's profile
>to Gourmand
- Recipe owner view other Gourmand profile
>to Ingredient seller
- Recipe owner view recipe owner's profile
>to recipe
- Recipe owner can create recipes
- Recipe owner can read recipes
>to comment
- Recipe owner can reply comment for recipes
- Recipe owner can read comment for recipes
- Recipe owner can update comment for recipes
- Recipe owner can remove comment for recipes
>to store profile
- Recipe owner can read store profile
### Ingredient seller

>to Ingredient seller
- Ingredient seller view recipe owner's profile
>to Recipe owner
- Ingredient seller view recipe owner's profile
>to Gourmand
- Ingredient seller view other Gourmand profile
>to recipe
- Ingredient seller can read recipes
>to comment
- Ingredient seller can read comment for recipes
>to store profile
- Ingredient seller can create store profile
- Ingredient seller can read store profile
- Ingredient seller can update store profile
- Ingredient seller can remove store profile

## User to Domain Object relations
### General User to Recipe/Store/Product
> general user could like and comment a recipe/store/product
- Register as general user and log in
- Go to home page
- Use the dropdown on the left side to choose recipe/store/product and enter the key words or name in the search box
- Click search on the right side of search box
- When search for a recipe, get a list of recipe from local database and Yummly API matching the key words
- When search for a store/product, get a list of store/product matching the key words
- Click a recipe/store/product and redirect to a detail page
- In this page, a general user could like or comment this recipe/store/product
### Recipe Provider to Recipe/Store/Product
> Recipe provider could only comment on his/her own recipe, NO like for recipes/stores/products
- Register as recipe provider and log in
- Go to home page
- Use the dropdown on the left side to choose recipe/store/product and enter the key words or name in the search box
- Click search on the right side of search box
- When search for a recipe, get a list of recipe from local database and Yummly API matching the key words
- When search for a store/product, get a list of store/product matching the key words
- Click a recipe/store/product and redirect to a detail page
- If clicked on the recipe he/she created, the recipe provider could comment on this recipe, but not like
- If clicked on other recipe/store/product, the recipe provider could not comment or like, but could see the comments and total liked amount
### Store Owner to Recipe/Store/Product
> Store owner could only comment on his/her own store/product, NO like for recipes/stores/products
- Register as store owner and log in
- Go to home page
- Use the dropdown on the left side to choose recipe/store/product and enter the key words or name in the search box
- Click search on the right side of search box
- When search for a recipe, get a list of recipe from local database and Yummly API matching the key words
- When search for a store/product, get a list of store/product matching the key words
- Click a recipe/store/product and redirect to a detail page
- If clicked on the store/product he/she created, the store owner could comment on this store/product, but not like
- If clicked on other recipe/store/product, the store owner could not comment or like, but could see the comments and total liked amount