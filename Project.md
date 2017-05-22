# Project-Description
Project Name: TBD <br>
Teammate: Chengyang Chen

## Problem statement
&ensp;&ensp;There’s always a moment that we are tired of eating outside and willing to try something new by ourselves at home. The problem here is that most of the time we don’t have the ready-to-go recipe in hand and confused about where to find the ingredient to cook. There might be other moment that we discover a great recipe and want to share it with others, but lack the platform to share it. Another problem is that some ingredients are hard to find, they are owned by local stores but local stores also lack the platform to sell them.

## Proposed solution
&ensp;&ensp;The solution to the above problem is creating a platform where gourmands could find the wanted recipe and know places to buy the ingredients. Recipe owners could share their recipes and instruction videos. Ingredient store sellers could post their stores and ingredients they have.

## Potential domain 
1. Recipe: Recipes include ingredients, Nutrition facts
2. Ingredient: ingredients of recipe
3. Nutrition facts
4. Local store: local store location sells ingredients
5. Instruction Video: recipe instruction

## Human users
1. Admin: full access to the website, do CRUD on content
2. Gourmand: guest
3. Recipe owner: create and share recipes
4. Ingredient seller: list available ingredients in his/her store
5. Anonymous: view recipe, view ingredient, view store information

## Goals for each human User
### Admin:
1. CRUD webpages
2. CRUD other users 
3. CRUD posts

### Gourmand:
1. Find recipes
2. Find places to buy ingredients
3. Know nutrition facts
4. Comment recipes
5. like recipes

### Recipe Owner:
1. Share recipes
2. Share instruction videos
3. have all access that a Gourmand user has

### Ingredient Local Seller:
1. Post contact info
2. Post ingredients items price
3. have all access that a Gourmand user has

### Anonymous:
1. View recipes 
2. View ingredients
3. View store information

## Relation with another user
### Admin->Other:
1~4. CRUD other type users

### Gourmand->Others:
1. follow recipe owner
2. like local ingredient seller

### Recipe Owner->Others:
1. like/comment local ingredient seller
2. follow other recipe owners. 

### Local Ingredient Seller -> Other:
1. Like/comment recipes 
2. Like/comment recipe

### Anonymous -> Other
1. view Local Ingredient seller profile
2. view Recipe owner profile. 

## Relations with the domain objects
### Admin->Object:
1. CRUD receipts page
2. CRUD ingredients page 

### Gourmand->Object:
1. like/comment receipts
2. like/comment ingredients

### Recipe Owner->Object:
1. CRUD receipts
2. CRUD instruction video. 

### Local Ingredient Seller -> Object:
1. CRUD ingredients.
2. CRUD store information.

### Anonymous -> Object
1. view receipts
2. view ingredients

## Object -> Object
1. Recipe: includes Ingredient, includes nutrition facts.
2. Ingredient: contains a list of the recipe have the ingredients, contains nutritious facts.
3. Nutrition facts: contains a list of recipe that has the nutritious facts. contains a list of ingredients that have the nutritious facts. 
4. Local store: list available ingredients. list of the relevant recipes. 
5. Online Video: list of ingredient, a list of nutrition.
