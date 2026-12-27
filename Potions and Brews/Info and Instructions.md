
#todo

### Ideas/ What I want
ingredients database
create weekly meal plan 
create shopping list from meal plan


i want to be able to select a recipe from a list and know what ingredients i need to get for it. 
more specifically, i want to be able to pair recipes with like ingredients and be able to make a list thet ‘goes together’

timing and freshness should be taken into account somehow if multiple recipes have similar ingredients, group them 
also highlight refrigerated vs frozen vs pantry items

right now i have a salad as a meal plan ingredient, but i dont need those ingredients until the day, or day before im going to make it.

I want a views of meals in the plan and whether or not its ready to make / i have what i need

How do i handle stock/boullions
Also beans - any white bean will do


### [[Instructions]]
#### Add a recipe


#### Recipe base views 
##### All Recipes 
Lists everything, no real filters 

##### Update Inventory
Shows inventory items with in stock toggle. 
update toggle, quantities and notes where necessary
This should be the first step in planning

##### Ready to make 
Lists recipes that has ingredient links and no missing ingredients. 
These are ‘ready to make’ right now… assuming inventory has been updated

##### Planning (needs a new actionable name)
Select items to add to meal plan 
toggle rcp_plan checkmarks 

##### Meal plan
Lists recipes that have rcp_plan checked, this weeks or months meal plan.
Tied to shopping/ food stamp day 

##### Shopping List
This shows 2 things.
- Low stock items. Which are items where the quantity on hand is less than the minimum. 
- Meal plan items. Items that are needed/ low in stock for recipe in the meal plan

##### Needs Fixing 
These are recipes that dont have ingredient links and arent skipped by rcp_skip_ing
maybe i can add ingredients that need fixing as well. 

##### Quality Control Script
Checks: 
- If recipes have linked ingredients and arent listed as rcp_skip_ing
- if ingredients have both categories and locations

Add additional if conditions before 
].filter(value != "").join(", ")


### Recipes 
#### Tags 
Cuisine (Asian, italian, puerto rican, american)
Difficulty (easy, hard)
cook time (30min)
cooking method (air fryer, oven, instapot)

#### Status 
Testing 
Not tested 
recipe book
