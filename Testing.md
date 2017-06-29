## Test user to user relation
A) Regular users follow/unfollow regular users/recipe providers/store owner
1. Regular user goes to their profile page
2. Regular user clicks follow/unfollow button in the profile page

B) All types of users can send message to any registered users
1. User goes to profile page of other users
2. User types message into the input eld under the ‘Leave me a message’ button 
3. User clicks the ‘Leave me a message’ button and the message sends.

## Test user to Domain Object
1. user login
2. user select recipe/store drop down on search bar
3. user type search content on search bar
4. user click on search
5. user views search results
6. user click one search result
7. user click like button to like/unlike store
8. user click plus to write comment
9. user click check to submit (delete comments is not allow intentionally for user)

## Test domain object to domain object One to Many:
> 1 store have many products Many to Many: one recipe have many ingredients one Ingredient can be many recipes. Recipe Provider
1. user login as recipe provider
2. go to profile page
3. click view all recipes
4. click add to added recipes.
5. on edit recipes page, add ingredients Store Owner
6. user login as Store owner
7. go to profile page
8. click view store
9. click view product list
10. click add to add new product

## Test searching a third party API
1. user login
2. go to home page
3. select the search type from user, recipe, product and store from the dropdown on the left of the search bar
4. click the right-side button to search (using recipe as example, search for "chicken")
5. get a list of local recipes and Yummly recipes (recipes from API) with name contains "chicken"

## Test detail page of searching a recipe with search term "chicken"
1. user login
2. go to home page
3. select the search type from user, recipe, product and store from the dropdown on the left of the search bar
4. click the right-side button to search (using recipe as example, search for "chicken")
5. get a list of local recipes and Yummly recipes (recipes from API) with name contains "chicken"
6. If click on a recipe, will go to the recipe detail page. The recipe detail contains the recipe name, total time to cook, number of servings and ingredients
7. If the recipe is get from Yummly API, it will have a instruction website embedded in an iframe. The recipe name, total time to cook, number of servings and ingredients are getting from the remote side, and comments and likes are stored in local database
8. If the user like this recipe, click the empty heart icon on the top of the page or in the footer. If no longer like this recipe, click the full heart and it becomes empty.
9. If the user wants to comment, click the plus icon on the right side of the comment section. A input eld will show below, write something and click the checkmark, the comment is created. The times icon is for clear the input area.

## Test profile view
1. Regular user profile (#!/profile) 
a) The photo, username, followers, followings are on the top of the page 
b) By clicking the ‘follower’/’following’ or the number listed below, the follower/following details will expand and show above the ‘follow’/’unfollow’ button 
c) User’s Liked Recipes and Collected Products are showed after the above information. The liked recipes are shown as default. User can switch between ‘Liked Recipes’ and ‘Collected Products’ by clicking those two buttons, and the according details will show after. 
d) User can follow/unfollow or like/unlike or collect/uncollect a user/recipe/product by click the user/recipe/product and go to the pro le of user/ detail page of recipe/product

2. Recipe Provider profile (#!/profile) 
a) The photo, username, followers, followings are on the top of the page 
b) By clicking the ‘follower’ or the number listed below, the follower details will expand and show above the ‘follow’/’unfollow’ button 
c) Click the ‘view all recipes’ button and jump to recipes list that lists all the recipes created by this recipe provider.

3. merchant profile (#!/profile) 
a) The photo, username, followers, followings are on the top of the page 
b) By clicking the ‘follower’ or the number listed below, the follower details will expand and show above the ‘follow’/’unfollow’ button 
c) Click the ‘view store’ button and jump to store owned by this merchant.

4. User account page (#!/account) 
a) The photo can be update by click the photo or the ‘upload photo’ button 
b) The username, email, rstname, lastname are shown in this page below the photo, user can update these information (except username) by change the contents of these elds can click the ‘update’ button 
c) The BMR information is also displayed in this page, people can change this value by click the ‘Count BMR and BMI’ button at right.

5. User inbox page (#!/account/inbox) 
a) The messages that people sent to this user will be listed in this page. 
b) User can delete a message by click the cross at the right of a message.

6. User count BMI & BMR page (#!/account/calorie) 
a) User can count their BMI & BMR in this page by input his/her weight, height, age and gender and click the ‘Count BMR and BMI’ button. The result of BMR will be updated into user’s record and shown in account page Detail page of a recipe ingredient: In a recipe detail page, the ingredient name is a hyper link to a detail ingredient page. In that page, the ingredient description and nutrition fact are getting from Edamam API. And the products list on the bottom section is stored in the local database. If click on the product link, it will direct to the product detail page.