## Objective
UniChef (name subject to change) is an app that allows people with minimal cooking skills to personalize their user profile according to diet, max prep time, max number of ingredients, cookware, and allergies in order to quickly sift through recipes and find/save recipes that are best suited for them. 

## Audience
The target audience includes college students and people that cook out of necessity rather than enjoyment. Users may also find the app useful if they don't have time to prepare extensive meals. This app can be used while preparing meals throughout the day (breakfast, lunch, dinner) or while grocery shopping. 

## Experience

Users should feel at ease when initially opening this app. The target audience (millennials who can't cook) expect clean design and fast-paced interactions to achieve instant results. Users presumably have limited time to waste on cooking and will likely choose to open this app out of necessity. Browsing through recipes should be the simplest experience possible for the target user. The intended design allows the user to quickly sift through recipes based on filtered preferences. If the user is already logged in and has set preferences, they will immediately be brought to the explore page. From there they can immediately select recipes to view, save, or add to their grocery lists. When

Supp, Allrecipes, and BigOven are apps that have a similar feel to what UniChef is trying to achieve. 

## Technical 

### External Services
This app will use a recipe API that can pull recipes, ingredients, and nutrition info from a database of over 300,000 recipes. This app will also use Parse to save user profile/preferences. 

### Screens
Each screen (except for the login) will display a tab bar at the bottom for easy navigation.
Login Screen - User can sign up or log in. This screen will not appear if the user is already logged in. 
Explore Screen - This screen will allow users to scroll through recipes that fit their personalized preferences and click through recipes that interest them.
Recipe Screen - Users can see further details about ingredients, prep time, supplies, and steps. 
Grocery List Screen - Allow user to save items from recipes to their grocery lists. Checkboxes next to ingredients allow the user to  cross out items. Lists can also be cleared.
Settings Screen - Page will appear after initial setup, but the tab bar button will allow the user to edit their preferences later on. 

### View/View Controllers/Classes 

### Data Models

## MVP Milestones

### Tasks 
-Finish Sketch Design
-Implement Recipe API
-Create classes/setup in Parse
-Create easy navigation between screens
-Add Facebook login/regular login screen to display every time a new user opens the app. 
-Add preference screen to display every time a new user is created or the tab bar button is selected.
-Parse through recipes for information to match preferences. 
-Display filtered recipes on Explore screen
-Display formatted recipe on Recipe screen