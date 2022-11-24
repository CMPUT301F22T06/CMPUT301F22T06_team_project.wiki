Meeting to order at 5:45
Meeting closed at 6:10

## Present:
- [X] Devin
- [X] Kirk 
- [X] Saheel
- [X] Joel
- [X] Shammy
- [X] Kevin


# Topics:
## SCRUM Meeting Minutes 
### Devin (headrick): 
1. What did you do?\
 Setup the meal planner and shopping card UI 
2. What are you going to do?\
 Finish setting up the meal planner UI.
 Implement the meal model class.
 Refactor and clean up all app code.
3. Is anything stopping you from doing this work?\


### Shammy (mhsiddiq): 
1. What did you do?\
Sort recipes and UI majority working nicely - looks cleaner
2. What are you going to do?\
Finish UI modification 
Highlight Ingredient when amount is zero 
3. Is anything stopping you from doing this work?\


### Joel (jak1): 
1. What did you do?\
Progress bar for recipes DB fetch working
Resolved github and android IDE issues
2. What are you going to do?\
Look into Javadoc generate error 
Check each ingredient expiry date, and if over set amount to zero 
3. Is anything stopping you from doing this work?\


### Kirk (rieberg1): 
1. What did you do?\
Learning how to do DB tests with espresso
2. What are you going to do?\
Model class tests 
Setu unit testing skeletons 
3. Is anything stopping you from doing this work?\ 


### Saheel (saheel): 
1. What did you do?\
Recipe types are not hardcoded classes anymore 
Recipe categories are now just an arraylist 
2. What are you going to do?\
Fix recipe model class to use 
3. Is anything stopping you from doing this work?\


### Kevin (kshao): 
1. What did you do?\
Worked with saheel on unit location, category of ingredients
Recipe types are not hardcoded classes anymore 
Setup Camera working with app (external intents) 
2. What are you going to do?\
Cant edit ingredient or recipe name after creation
Default ingredient is 1
3. Is anything stopping you from doing this work?\


## TODO:
Implement add ingredients to the shopping cart if the existing ingredient list does not have enough for the meals in the meal planner. 
Saheel 

Save images to firestore (figure out how)
Recipe categories have to be stored in DB 
Ingredients categories, locations, units, need to be stored in DB
Change text prompts in recipe UI to hints
Fix Recipe Add/edit UI to look better (scrollview) 
Recipe model class should reference the actual ingredient from the adapter 
Comment the recipe app partitions 
Dark mode breaks the app
Photo keeps turning 90 degrees clockwise

Unit / Location / ingredient category / recipe type CANNOT BE DELETED IF THEY’RE IN AN INGREDIENT




## Discussion 
Espresso tests can be recorded via recording live actions with the emulator and the associated code is generated automatically

## Questions/Assumptions
