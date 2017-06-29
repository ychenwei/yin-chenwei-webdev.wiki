# Project-Description
### Project Name: <br>
All About Food <br>
### Teammate: <br>
Chengyang Chen<br>
Chenwei Yin<br>
Yuqing Zhong<br>

## Problem statement
There’s always a moment that we are tired of eating outside and willing to try something new by ourselves at home. The problem here is that most of the time we don’t have the ready-to-go recipe in hand and confused about where to find the ingredient to cook. There might be other moment that we discover a great recipe and want to share it with others, but lack the platform to share it. Another problem is that some ingredients are hard to find, they are owned by local stores but local stores also lack the platform to sell them.

## Proposed solution
The solution to the above problem is creating a platform where gourmands could find the wanted recipe and know places to buy the ingredients. Recipe owners could share their recipes and ingredient. Store sellers could post their stores and products they have.

## Domain Object 
CRUD-able Object: 
1.	Recipe: a recipe contains ingredients, nutrition fact
2.	Store: store sells a list of products
3.	Merchandise: product sold in a store
4.	Association: includes comments, messages, likes and follows

Read-only Object (data from external API):
1.	Ingredient: ingredient of recipe, including description, nutrition fact
2.	Nearby supermarket: a list of nearby supermarkets
3.	BMI&BMR: get BMI and BMR by providing weight and height
4.	Nutrition fact: contains the nutrition fact of an item

## Human users
1.	General user: registered general user
2.	Recipe provider: provide recipes
3.	Store owner: list a list of products in this website and sell them in store
4.	Admin: full access to the website, do CRUD on contents
5.	Anonymous: guest of the website 

## Goals for each human User
### General user:
1.	Login to the website as a general user
2.	Logout from the website
3.	Search and get a list of users, recipes, stores or products
4.	See the detail of a specific user, recipe, store or product
5.	Compute the BMI and BMR by providing weight and height
6.	Search nearby supermarkets

### Recipe Provider:
1.	Login to the website as a recipe provider
2.	Logout from the website
3.	CRUD a recipe under his/her account
4.	Search and get a list of users, recipes, stores or products
5.	See the detail of a specific user, recipe, store or product
6.	Compute the BMI and BMR by providing weight and height
7.	Search nearby supermarkets

### Store owner:
1.	Login to the website as a store owner
2.	Logout from the website
3.	CRUD the store under his/her account
4.	CRUD the list of products under the store under his/her account
5.	Search and get a list of users, recipes, stores or products
6.	See the detail of a specific user, recipe, store or product
7.	Compute the BMI and BMR by providing weight and height
8.	Search nearby supermarkets

### Anonymous:
1.	Register as one of general user, recipe provider or store owner
2.	Search and get a list of users, recipes, stores or products
3.	Search nearby supermarkets

### Admin:
1.	Login as admin 
2.	Logout from the website
3.	CRUD all types of users, including general user, recipe provider and store seller
4.	CRUD all the recipes
5.	CRUD all the stores
6.	CRUD all the products
7.	CRUD all types of association, including comments, messages likes and follows

## Relation with another user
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
No relation to others, because this is not a human user

### Admin -> other:
No relation to others, because this is not a human user

## Relations with the domain objects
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

## Domain object -> Domain object
### Recipe -> object:
1.	Recipe contains ingredient
2.	Recipe contains nutrition fact
3.	Recipe contains comment
4.	Recipe contains like

### Store -> object:
1.	Store contains a list of products
2.	Store contains comment
3.	Store contains like

### Product -> object:
1.	Product is sold in a store
2.	Product listed in ingredient page
3.	Product contains comment
4.	Product contains like

### Association -> object:
1.	Recipe has comments and likes
2.	Store has comments and likes
3.	Product has comments and likes

