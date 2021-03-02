# Login

##### As an unauthorized user or guest, I want to be able to login through a form so that I can save workouts.

### Questions

-   Will the user enter a username or an e-mail address to login?
    -   The user will enter a valid e-mail/password combination to login
-   Which route(s) will be used for login?
    -   The user will login via the `/login` route
-   Which route(s) will the user be redirected to after successful login?
    -   The user will be redirected to the homepage located at the `/` route
-   What will happen if the user attempts to login with an e-mail that does not yet exist in the database?
    -   The user will see an error message on the page, `Invalid e-mail or password`
-   What will happen if the user attempts to login with an incorrect password?
    -   The user will see an error message on the page, `Invalid e-mail or password`
-   Will logging in utilize session-based or token-based authorization?
    -   Logging in will utilize session-based authorization

### Acceptance Criteria

1. Given that I'm an unauthorized user and
    - When I'm on the `/login` route
    - Then I am presented with a login form with e-mail and password fields, a "Login" button to submit the form, and a "Register" hyperlink
2. When I fill out and submit the form with an incorrect e-mail/password combination by pressing Enter or the "Login" button
    - Then I am presented with a red error message that states, `Invalid e-mail or password`.
3. When I fill out and submit the form with an e-mail that does not exist in the database by pressing Enter or the "Login" button
    - Then I am presented with a red error message that states, `Invalid e-mail or password`.
4. When I fill out and submit the form with a valid e-mail/password combination by pressing Enter or the "Login" button
    - Then I will be redirected to the `/` route (homepage)
5. When I click the "Register" hyperlink
    - Then I will be redirected to the `/register` route
6. Given that I am a logged-in/authorized user
    - When I refresh the homepage at the `/` route
    - Then I will see a "Logout" hyperlink at the top of the page
7. Given that I am a logged-out/unauthorized user
    - When I navigate to the homepage at the `/` route
    - Then I will see a "Login" hyperlink at the top of the page

# Signup

##### As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access DinoFlow

### Questions

-   Will the user enter an email address to signup?
    -   User will sign up with a valid email address
-   Will users need to confirm their password during signup?
    -   Users will need to confirm their password
-   What routes will be used during signup?
    -   Users will be directed to `/register`
-   Where should users be redirected to after signup?
    -   Users will be directed to `/`
-   What happens if the user with the username or email already exists?
    -   Display the message `Invalid login`
-   What happens if the user enters the wrong password confirmation?
    -   Display the message `Invalid login`

### Acceptance Criteria

1. Given that I'm a user who has not signed up yet and
    - When I'm on the /signup route
    - Then there will be a signup form with an email, username, password field, confirm password field and a "Sign Up" button to submit the form
2. When I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
    - Then at the top of the form, I will see a red message `User with that email or username already exists.`
3. When I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
    - Then at the top of the form, I will see a red message `Password must be at least 6 characters long.`
4. When I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    - Then I will be redirected to the homepage at the `/` route
5. Given that I am a user that just signed up
    - When I refresh the homepage at the `/` route
    - Then I will still be logged in

# Logout

##### As a logged-in user, I want to logout via a button on the navigation, so that I can potentially switch accounts

### Questions

-   Will the user be able to see the logout button in the navigation bar?
    -   User will have access to `logout` in the nav bar
-   Where will the user be redirected once the logout button is pressed?
    -   User will be redirected to `/` page
-   What will happen to their session id?
    -   Session id will be removed
-   Will the user still be able to see his/her workouts?
    -   Logged out user cannot view workouts
-   Will the user still have the ability to search, create, or save workouts?
    -   Logged out users cannot perform these actions.

### Acceptance Criteria

1. When I press the logout button in the navigation bar
    - Then I will be redirected to the `/` route and my session id will be removed
2. Given that I am a logged out user
    - Then I will not be able to search, create, or save workouts
3. Given that I am a logged out user
    - Then I will not be able to see the logout button; rather, I will see the login or register button.

# Guest User

##### As an unauthorized user, I will not have access to WeightWatch's features.

### Questions

-   Will the guest user be able to access WeightWatch's main features?
    - Guest users will be directed to the `/login` route to access the app

### Acceptance Criteria

1. Given that I am a logged out user and
   - When I try to access any of the app's routes
   - Then I will be redirected to the `/login` route

# Workouts

#### As a logged-in user, I want to be able to create and save workout plans.

### Questions

-   Which route will be used to view all workout plans?
    - The `/workouts` route will be used to view all workout plans
-   What will happen when a user clicks on a workout plan?
    - The workout plan will expand to show all information associated with that workout
-   Which route will be used to create/update/delete workout plans?
    - A dropdown at the `/workouts` route will be used to perform all workout CRUD operations
-   Will users be able to modify workouts created by other users?
    - Users cannot modify workouts created by other users
-   Which route will be used to search for workout plans?
    - The `/search?=` route will be used to display workouts with names matching a search query
-   Which route will be used to view individual workout plans?
    - The `/workouts/:id` will be used to view individual workouts
-   Will users be able to save other users' workouts?
    - Users will be able to save other users' workouts to display on the homepage

### Acceptance Criteria

1. Given that I'm a logged-in user and 
    - When I navigate to the `/workouts` route
    - Then I will be able to perform all CRUD operations on each workout plan
2. When I create a new workout
    - Then I will be able to select from a list of pre-existing exercises to add to my workout
3. When I edit or delete a workout plan at the `/workouts` route
    - Then I will see a modal with the relevant edit and delete fields
4. When I'm on the homepage at the `/` route and 
    - When I input a search term into the search bar
    - Then I will be redirected to the `/search?=` route that displays a list of all workouts relevant to the search query
5. When I'm on the `/workouts/:id` route and
    - When I click on a green `Add to Watchlist` button
    - Then the button will become a gray `Remove from Watchlist` button, and the workout will be added to my homepage display
6. When I'm on the `/workouts/:id` route and
    - When I click on a gray `Remove from Watchlist` button
    - Then the button will become a green `Add to Watchlist` button, and the workout will be removed from my homepage display

# Stats Tracking

#### As a logged-in user, I want to be able to track my weight and max lifts.

### Questions
- Which exercises will users be able to track progression of?
   - Users will be able to track progression of their max bench press, deadlift, and squat weight
   - Users will also be able to track their body weight progression
- How will the progression be displayed?
   - Weight progression will be displayed on a line graph (x-axis: dates, y-axis: weight in lbs)
- Will users be able to add/edit/delete individual data points on their progression graphs?
   - Users will be able to perform all CRUD operations on their graphs at the `/` route
- Will there be a max number of entries that users may add to their progression graphs?
   - There will not be a max number of entries

### Acceptance Criteria
1. Given that I'm a logged-in user and
    - When I navigate to the `/` route
    - Then I will see a graph displaying my weight progression
2. When I click an `Add` button on the graph
    - Then a modal will open to reveal a form that will add an additional data point to the graph (with current date)
3. When I click a data point on the graph
    - Then the same modal will open to allow users to edit or delete that specific data point
4. When I click on a 'Bench Press' button
    - Then the graph will update to reflect max bench press weight progression
5. When I click on a 'Squat' button
    - Then the graph will update to reflect max squat weight progression
6. When I click on a 'Deadlift' button
    - Then the graph will update to reflect max deadlift weight progression
