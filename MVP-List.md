# iBuy MVP List

iBuy, is an online e-commerce platform which any user can post goods for sale and buyers can choose the maximum price in which they would like to purchase an item for.  The site takes its inspiration from the online auction site eBay and is only meant as a project portfolio piece.

1. Authentication (2 days)
   - Users can Sign Up
      - Rails validates password length
      - Rails validates password confirmation matches (user will need to enter 2 identical passwords)
      - Rails validates uniqueness of username
      - Rails ensures that session_token is unique
      - Logs user in upon sign up
   - Users can Log In
      - User can refresh the page and stay logged in
      - Displays Log out option to user
      - Does not allow user to navigate to Log In Route
   - Users can Log Out
      - Displays Log In and Sign Up Option to user
      - Does not allow user to navigate to protected routes
   - App has a demo Log In

2. Deployment
   - App is deployed on Heroku

3. GitHub Repository README
   - App's GitHub repository has a presentable README describing the App and giving any instructions needed

4. Product Search
   - App allows user to search for items and displays relevant results
      - Displays title
      - Displays picture
      - Displays current price
      - Displays time left

5. Product Details
   - App allows user to view details of items they click on
      - Displays all Product details (title, description, current bid, number of bids, shipping, owner username)
      - Allows user to watch items

6. Bid
   - App allows user to place bid and see time remaining in current time

7. User Profile
   - App allows to user to see lists of
      - items they are watching
      - items they bid on
      - items they purchased

9. User Settings
   - App allows user to change their password and location (address)

10. Selling Items
   - App allows user to post items for sale with
      - photos
      - title
      - description