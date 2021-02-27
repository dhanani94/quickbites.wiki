## Objective / Vision
Usually when meal tracking it's a process of getting out my phone and spending 5minutes searching, editing, and adding multiple entries to a spreadsheet or app to track calories/macros. This can become tedious and it might never become a habit. 

Ideally it would be cool to use an application, that can be configured to ones routine, without having to adjust ones routine to the way the application works.

### Journaling
This might be quickly jot down what I'm eating in text or picture form and go back later and enter the actual data too. Or even pre-plan and log a menu plan for the next couple of days and then just ticking them off as actually eaten when the time has come.

We are more likely to consistently track consumption of small snacks, when it only take a moment. In the far future, the back-end could predict what items a meal was composed of based on the raw input data. 

Another thing could be incremental complexity of what is being tracked. There could be a `getting into the habit` mode, which starts off very simple and increasingly becomes more complex. In the beginning we are tracking only a rough outline of the food and in the end get into macro nutrient planning. Similar to the idea of getting into the habit of flossing, one starts only with one tooth daily and then builds up from there.

### Labeling
Secondly, most meal trackers break down meals into "breakfast, lunch, dinner, snack" however, people (including the pandemic version of me) are not always able to use these standard buckets. Culturally, some people tend to have four meals whilst others have two. It would be cool to add entries without having it tied to "meal". 

The traditional way of assigning meals might be complemented by simply adding a timestamp and or geolocation to the consumption. This way, one could see over time, what are dangerous and what healthy hours, maybe even places.

In addition to that, sleep patterns could be a very insightful datapoint to view alongside ones diet.

The application could offer a setting to configure categories, thus providing a traditional breakfast, lunch, dinner, snack pattern but with the possibility for the user to name and assign their own categories.

In the far future the entry times of the user's eating habits could be used to cluster and figure out what these buckets are and what times the user is likely to eat. 

### Privacy
Dieting data is a very private matter. The application should treat the careful handling of such data with the highest priority.

### Insight
Lastly, this app should be useful. Once all the data is stored, the user should be able to look at a pretty chart containing their calorie/macro trends. The goal would be to aid the user to gain insight into their dietary habits and make adjustments accordingly.

We could also have goals that the user is able to set and have markers for which days the goals are met. 

## Initial Functionalities 
* Login screen 
* Quick bite home screen (to add unstructured photos/text)
* Edit bites screen (to structurize data)
* DB/local storage for persistence 
  - raw data 
  - bites/meals 
  - ingredients
* API plugin for calorie info (Fatsecret or Nutritionix)
* Chart view to show trends 

## Inspirations
https://github.com/markormesher/macro-tracker
 
## Frontend stack
* React
* TypeScript
* Next.js
* Tailwind CSS with PostCSS
* ESLint/Prettier

## Backend stack
* flask, flask-login
* SQLAlchemy
* Postgres

