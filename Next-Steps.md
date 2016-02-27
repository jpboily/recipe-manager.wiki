Now that the basic have been put in place for the application, we need to bring the application a bit further. Here are the next development steps.

## User management

We need to protect the application because the rights to those recipes are private. We have the rights to use them for our own, but we do not have the rights to publish them to anyone.

### User Model

### User Roles

### User CRUD Section

### User routes access

## Theming

Once the site is protected, we'll want to give it a minimum of styling to at least be able to change pages through a menu and access the recipes we had on mobile as soon as possible.

We'll guide ourselves on https://www.railstutorial.org/book/filling_in_the_layout to get a general idea on the workflow to create beautiful rails app.

### Header/Footer

### Menu

### Responsiveness

## I18N

We are French Canadian. I speak english very well, but not my girlfriend. So, the application needs to be available in french and english ;). I started in english to be able to reach a greater public, but before long I'll be asked to provide texts in french :).

## Recipe

We are already able to add recipes, but there is some upgrades needed. We need to be able to add the products and/or ingredients when we create the recipe. We don't want to have to do this afterwards.

This will require ajax integration to add products to the system if they don't exists and we'll use some kind of data tables to be able to add as many ingredients as we need before we create the recipe.

For now, the preparation and cooking time are included in directions field (which needs to be renamed), but since they are important notes to a recipe, we need to create elements just for them.

We might want to improve the recipe list presentation as well. As time goes by, we'll have a relatively long list of recipes and scrolling to find one won't be efficient. We will need to include pagination in the list.

### Renaming Directions

Change directions column to preparations

### Add Preparation/Cooking times

### Ingredient form in recipe new/edit

### Product ajax form

### Ingredient Datatable

### Recipe List Pagination

### Recipe category

It would also be appropriate to categorize the recipes. The following categories should be created:

* Breakfast
* Snack
* Shake
* Appetizer
* Entrée
* Dessert
* Side Dish
* Condiments

## Search Engine

For now we won't have a lot of recipes, but when the list gets bigger, we'll want to have a complete search engine to find the recipe we want.

### Search Engine Form

* Search by keywords in title/directions
* Search by source
* Search by review
* Search by ingredient(s)

### Search Engine Results

* Sort by title
* Sort by date
* Sort by review
* Sort by preparation time
* Sort by cooking time