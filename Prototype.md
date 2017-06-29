## User to User relations

### General User to other User
> General user could follow and send message to other user
- Log in as general user
- Use the dropdown on the left side to choose user and enter the key words or name in the search box
- Click search on the right side of search box
- Select a user from the list and be redirected to the user profile page
- click the follow button to follow
- enter the message in the message box and click "leave me a message"
OR
- Go to own profile
- Click the follower/following number, get a list of follower/following
- Click the name of the follower/following and be redirect to his/her profile page

### Recipe Provider to other User
> Recipe provider could send message to other user, but NOT follow other user
- Log in as recipe provider
- Use the dropdown on the left side to choose user and enter the key words or name in the search box
- Click search on the right side of search box
- Select a user from the list and be redirected to the user profile page
- click the follow button to follow
- enter the message in the message box and click "leave me a message"
OR
- Go to own profile
- Click the follower number, get a list of follower
- Click the name of the follower and be redirect to his/her profile page

### Store Owner to other User
> Store owner could send message to other user, but NOT follow other user
- Log in as store owner
- Use the dropdown on the left side to choose user and enter the key words or name in the search box
- Click search on the right side of search box
- Select a user from the list and be redirected to the user profile page
- click the follow button to follow
- enter the message in the message box and click "leave me a message"
OR
- Go to own profile
- Click the follower number, get a list of follower
- Click the name of the follower and be redirect to his/her profile page

### Admin to other User
> Admin could CRUD all the user
> Admin could follow and send message to other user
CRUD a user:
- Log in as admin
- In home page, click the admin button on the top, redirected to the admin control page
- Click user to get a list of users
- In the list page, enter the fields to create new instance
- Click times icon on the right side to remove an instance
- Click pencil to be redirect to edit page to get full access of editing
Follow and send message to other user:
- Log in as admin
- Use the dropdown on the left side to choose user and enter the key words or name in the search box
- Click search on the right side of search box
- Select a user from the list and be redirected to the user profile page
- click the follow button to follow
- enter the message in the message box and click "leave me a message"
OR
- Go to own profile
- Click the follower/following number, get a list of follower/following
- Click the name of the follower/following and be redirect to his/her profile page

### Anonymous to other User
> Anonymous could only search and get a list of matching results, no detail page
- Go to home page
- Use the dropdown on the left side to choose user and enter the key words or name in the search box
- Click search on the right side of search box
- Get a list of store/product matching the key words
- If want to go to detail page, need to log in first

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

### Admin to Recipe/Store/Product
> Admin could CRUD all the recipes/stores/products
> Admin could CRUD comment
> Admin could like and comment a recipe/store/product
Like a recipe/store/product:
- Go to home page
- Use the dropdown on the left side to choose recipe/store/product and enter the key words or name in the search box
- Click search on the right side of search box
- When search for a recipe, get a list of recipe from local database and Yummly API matching the key words
- When search for a store/product, get a list of store/product matching the key words
- Click a recipe/store/product and redirect to a detail page
- In this page, admin could like or comment this recipe/store/product
CRUD a recipe/store/product/comment:
- In home page, click the admin button on the top, redirected to the admin control page
- Click recipe/store/merchandise/comment to get a list of recipe/store/merchandise/comment
- In the list page, enter the fields to create new instance
- Click times icon on the right side to remove an instance
- Click pencil to be redirect to edit page to get full access of editing

### Anonymous to Recipe/Store/Product
> Anonymous could only search and get a list of matching results, no detail page
- Go to home page
- Use the dropdown on the left side to choose recipe/store/product and enter the key words or name in the search box
- Click search on the right side of search box
- When search for a recipe, get a list of recipe from local database and Yummly API matching the key words
- When search for a store/product, get a list of store/product matching the key words
- If want to go to detail page, need to log in first