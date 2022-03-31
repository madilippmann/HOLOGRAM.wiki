## 1. POSTS
### CREATE
> As a logged in user, I would like to make a post so that I can share my life with everyone.
#### Acceptance Criteria: I should be able to...
* Click a button on the home/feed page that takes me to a 'create new post' form
* Click a button on my user page that takes me to a 'create new post' form
* Choose the picture/video that I want to post
* Know whenever the picture/video is done loading (uploading to S3)
* Enter in a caption for the post
* Receive error messages if I type too many characters for my caption
* Click a button to cancel the upload if needed and get redirected back to the page I came from
* Click a button that uploads my post when I'm done
* See my new post on my feed after getting redirected to the feed
* See the new post on my profile page

### READ
> As a logged in user, I want to be able to see every user's posts.
#### Acceptance Criteria: I should be able to...
* Go to my home page/feed and see the posts from the people that I follow in chronological order
* Go to someone's profile page and see all of their posts in chronological order
* Go to my profile page and see all of my posts in chronological order
* See the post image/video, author, and caption of all of the posts
* Click on a post to see more details such as the post caption and comments

### UPDATE
> As a logged in user, I want to update a post of mine so that I can correct any mistakes I've made.
#### Acceptance Criteria: I should be able to...
* Click a button on the post's page to take me to a form that has the existing caption there for me to edit
* Change my post's caption
* Receive error messages if I type too many characters
* Click a button to cancel the edit if needed and take me back to the post page
* Click a button that posts the update when I'm ready
* See a notification if my edit succeeded or not after submitting the edit
* See my updated post on the post page once the edit goes through

### DELETE
> As a logged in user, I want to be able to delete a post of mine.
#### Acceptance Criteria: I should be able to...
* Click a button on the post page that will pop up a confirmation message before completely deleting the post
* Cancel or confirm deletion
* See my post disappear off the page so that I know it's been deleted
* Never see the post on the site again

## 2. COMMENTS
### CREATE
> As a logged in user, I would like to comment on any post.
#### Acceptance Criteria: I should be able to...
* Type a message into an input box on the post page
* Click a button to post that comment after I'm done typing it
* Receive error messages if I type too many characters or if I leave the input blank
* See my message on the post after I hit send
* See the input box clear my message after I hit send
* Be notified if something went wrong while posting my comment

### READ
> As a logged in user, I want to read comments that users have made on any post.
#### Acceptance Criteria: I should be able to...
* See all of a post's comments on the post page
* See the comment poster's username, profile picture, and the comment itself along with how long ago the comment was posted

### EDIT
> As a logged in user, I would like to edit any comment that I've made.
#### Acceptance Criteria: I should be able to...
* Click a button on any comment I've made that will turn my comment into an editable input box
* Change the text of my comment in that input box
* Click a button to save the edited comment in place
* Click a button to cancel the edit and revert back to the already existing text
* See the newly edited comment after hitting the save button

### DELETE
> As a logged in user, I would like to delete any comment that I've made.
#### Acceptance Criteria: I should be able to...
* Click a button on my message that will pop up a confirmation before completely deleting the comment
* Cancel or confirm deletion
* See my comment disappear off of the post page after deletion

## _STOPPED EDITING HERE, PLEASE FINISH EDITING_

## 3. POST LIKES
### CREATE
> As a logged in user, I want to "like" a post so that I can engage with other users.
#### Acceptance Criteria: I should be able to...
* See a like button next to every post in the home/feed page
* See a like button on the post page
* Click the like button on any post
* See visual confirmation that I liked the post (or if the like didn't go through)

### READ
> As a logged in user, I want to see the amount of likes on each post so that I can behave like a conceited ape.
#### Acceptance Criteria: I should be able to...
* See an accurate like count on every post
* See that I've liked a particular post or not on the home/feed page as well as the post page

### DELETE
> As a logged in user, I want to unlike a post that I've previously liked.
#### Acceptance Criteria: I should be able to...
* Click the like button on any post that I've already liked in order to remove that like
* See visual confirmation that I've removed my like
* Never see my like again on both the post page and the feed page until I like it again
* See the like count decrement on the post page and the home/feed page



## 4. FOLLOWS
### CREATE
> As a logged in user, I want to follow other users so that I can see their posts in my feed.
#### Acceptance Criteria: I should be able to...
* See a 'follow' button on any users profile page
* Click the follow button to add me as a follower of the specified user
* See visual confirmation that my follow went through
* See my account in their 'followers' list
* See that user in my 'follows' list

### READ
> As a logged in user, I would like to see myself and other user's follow and following count.
#### Acceptance Criteria: I should be able to...
* Go to a user's page and see the number of followers they have and how many people they're following
* See my follow/following count on my profile page
* Click on any user's followers count on their profile page to see a list of users that are following that user
* Click on any user's following count on their profile page to see list of users that user is following

### DELETE
> As a logged in user, I would like to remove myself as a follower from someone I'm already following.
#### Acceptance Criteria: I should be able to...
* Click an 'unfollow' (same button pressed to follow) button that will remove me from the user's followers and remove them from my follows
* See the respective followers/following count decrement on both their profile page and my own
* No longer see their posts in my feed
