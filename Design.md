# Project-Design
**Project Name:<br>** 
TBD <br>
**Team member: <br>**
Chengyang Chen<br>
Chenwei Yin<br>
Yuqing Zhong<br>

## Object and Object Class Diagram
![Object&Object Class Diagram](https://github.com/ychenwei/yin-chenwei-webdev/blob/master/wiki_attach/object:object-classDiagram.png)

### Recipe -> object:
1.	Recipe contains many ingredients
2.	Recipe contains a nutrition fact of the recipe

### Ingredient -> object:
1.	Ingredient contains a nutrition fact of the ingredient
2.	An ingredient could be used in many recipes

### Store -> object:
1.	Store contains a list of products

### Product -> object:
1.	A product is sold in a store
2.	a product is listed in a ingredient page which has the same name with the product

### Nutrition Fact -> object:
1.	A nutrition fact is get from API when the ingredient is presented
2.	A nutrition fact is get from API when the recipe is presented

## User and Object Class Diagram
![User&Object Class Diagram](https://github.com/ychenwei/yin-chenwei-webdev/blob/master/wiki_attach/user:object-classDiagram.png)

### General user -> object:
1.	Like/unlike recipe
2.	Comment on recipe
3.	Like/unlike store
4.	Comment on store
5.	Like/unlike product
6.	Comment on product

### Recipe provider-> object:
1.	CRUD recipe
2.	Comment on his/her own recipe

### Store owner -> object:
1.	CRUD store
2.	CRUD product
3.	Comment on his/her own store
4.	Comment on his/her own product

### Anonymous -> object:
1.	Search and get a list of users, recipes, stores or products
2.	Search nearby supermarkets

### Admin -> object:
1.	CRUD all the recipes
2.	CRUD all the stores
3.	CRUD all the products
4.	CRUD all types of association, including comments, messages likes and follows

## User and User Class Diagram
![User&User Class Diagram](https://github.com/ychenwei/yin-chenwei-webdev/blob/master/wiki_attach/user:user-classDiagram.png)

### General user -> others:
1.	Follow/unfollow recipe provider
2.	Send message to recipe provider
3.	Follow/unfollow store owner
4.	Send message to store owner

### Recipe provider -> others:
1.	Send message to general user
2.	Be followed by general user

### Store owner -> others:
1.	Send message to general user
2.	Be followed by general user

### Anonymous -> others:
Search and get a list of users matched the search term

### Admin -> other:
CRUD all types of users, including general user, recipe provider and store seller