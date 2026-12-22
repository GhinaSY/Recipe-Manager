Recipe Manager

A simple full-stack web app to save, search and organize recipes. It keeps all your recipes in one place, so you can quickly find what you want to cook.

Project Goals
Let users add, view, edit and delete recipes
Make recipes easy to find by name, ingredient or category
Keep the front end and back end clearly separated
Front-End Plan

Technologies: HTML, CSS, JavaScript

Home page: a list of recipe cards showing name and category
Search and filter: a search bar and a category dropdown
Recipe page: ingredients and step-by-step instructions
Add/Edit form: input fields with checks for missing information
Delete confirmation: asks before removing a recipe
Responsive design: works on phones and computers
Back-End Plan

Technologies: Java, Spring Boot, MySQL

Data
Recipe: id, title, category, instructions
Ingredient: id, recipe id, name, quantity
API Endpoints
Method	Endpoint	Purpose
GET	/api/recipes	List recipes, with optional search and category filters
GET	/api/recipes/{id}	Get one recipe
POST	/api/recipes	Add a recipe
PUT	/api/recipes/{id}	Update a recipe
DELETE	/api/recipes/{id}	Delete a recipe
Server Responsibilities
Validate the data sent by the front end
Store and retrieve recipes from the database
Return clear error messages, such as "Recipe not found"
