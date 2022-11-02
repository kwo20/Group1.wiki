## **User Story 1: Create account**  
As a user I want to be able to go to the website where I will be prompted to either log in or create an account with the website. After I create an account, I will then be prompted to log in with my newly created account

### Priority: High
### Risk: High
### Core Feature
### Story Points: 5

Task Breakdown:

1. Create a database that can hold user information.

2. Code a way for users to input a username and password.

3. Query the database to add the users into the user table.

4. Prompt users to login with the newly created account.

5. Compare against the database to either login the user or not.

## **User Story 2: Post**
After I sign in with my account, I would like to see a text box where I will create my post. Inside of the box, I will be prompted to enter all the information for that post. Then I will click submit and the post will be placed on my timeline so that my friends can see.

### Priority: High
### Risk: High
### Core Feature
### Story Points: 5

Task Breakdown:

1. Create a posts table in the database to store information on the post content, time posted, and who posted it..

2. Create prompt for user to input post content and submit it.

3. Store this information into the posts table in the database.

4. Create a way to show user's post on their timeline in chronological order.

## **User Story 3: Add Friend**
As a user I want to be able to add friends. After getting to my friend's page I would see a button to follow them. Then I would click the button and my friend would receive a request. If they accept they will be added to my friend's list.

### Priority: Medium
### Risk: Low
### Core Feature
### Story Points: 2

Task Breakdown:

1. Implement a way in the database to store which people someone is following.

2. Create a button on a user's page that will allow other users to send the user a friend request.

3. Create a page that will show who has sent friend requests along with an accept and deny button.

4. If accept, add the user to the other user's friend list.

5. If deny, remove the friend request without making the two users friends

## **User Story 4: Interact with Posts**
As a user I want to be able to view and interact with my friends posts. While I'm logged in and on the my page or my friend's page, I expect to see several buttons to interact with my posts such as a like button, a comment button, or a share button. If I click on the like button the post will have a number appear showing how many likes it has. If I click on the comment button I will be prompted to write a message that will appear beneath their post. Lastly, if I click on the share button, the post will be put on my timeline.

### Priority: Medium
### Risk: High
### Core Feature
### Story Points: 5

Task Breakdown:

1. On all posts create buttons for liking, commenting, and sharing.

2. Make the like button increase a like counter on a post when pressed.

3. Create a list of posts that have been shared by a user in their account information.

4. Display shared posts on a user's timeline along with their own posts.

5. Create a comments list for a posts information.

6. Make a prompt for a user to input and submit a comment.

7. Add the comment to the database.

8. Display comments under the post it is made for.



## **User Story 5: Search for Friend**
As a user I want to be able to search for my friends.

### Priority: Medium
### Risk: Low
### Core Feature
### Story Points: 2

Task Breakdown:

1. Create a search bar.

2. Prompt a user for input in the search bar.

3. Query the database for all users with similar names to the inputted search.

4. Create a display to show the results to the user.

## **User Story 6: Edit Post**
As a user I want to be able to edit or delete my post . When I am logged into my account, if I click on one of my posts I can see a two options, I can either edit my post or delete my post. If I click edit, I will see the previous information I filled in and be prompted to change that information to my liking. If I click delete post, the post will be deleted.

### Priority: Medium
### Risk: Low
### Not Implemented
### Story Points: 3

Task Breakdown:

1. Create a delete and edit button on the webpage.

2. Remove the post from the database when the delete button is pressed.

3. Prompt the user for edits to their post when the post button is pressed.

4. Update the database with the edited post.

5. Display the edited post on the page.


