## 1. POSTS
### CREATE
> As a logged in user, I would like to make a post so that I can share my life with everyone.
#### Acceptance Criteria: I should be able to...
* Click a button that takes me to a 'create new post' form
* Upload my picture/video
* Enter in a caption for the post
* Receive error messages if I type too many characters or do something wrong
* Click a button to cancel the upload if needed
* Click a button that uploads my post when I'm done
* See my new post on my feed (redirect to feed after submission)




#### Acceptance Criteria: I should be able to...
* Click a button that takes me to a 'create new post' form, where I can upload my picture/video, and caption for the post
* Receive error messages if I type too many characters or do something wrong
* Click a button to cancel the upload if needed
* Click a button that uploads my post when I'm done
* See my new post on my feed (redirect to feed after submission)




### READ
> As a logged in user, I want to be able to see all posts.
#### Acceptance Criteria: I should be able to...
* Go to my feed and see the posts from the people that I follow
* Go to someone's profile page (including my own) to see all of their (or my) posts
* See the author, image, and caption of all of the posts
* Click a post to see more details such as the post caption and comments

### UPDATE
> As a logged in user, I want to update a post of mine so that I can correct any mistakes I've made.
#### Acceptance Criteria: I should be able to...
* Click a button to take me to a form that has the existing post info there for me to edit
* Change my posts description
* Receive error messages if I type too many characters
* Cancel the edit if needed
* Click a button that posts the update when I'm ready
* See a notification if my edit succeeded or not after submitting
* See my updated post after the edit goes through

### DELETE
> As a logged in user, I want to be able to delete a post of mine.
#### Acceptance Criteria: I should be able to...
* Click a button that will pop up a confirmation message before completely deleting the post
* Cancel or confirm deletion
* See my post disappear off the page so that I know it's been deleted
* Never see the post on the site again

## 2. COMMENTS
### CREATE
> As a logged in user, I would like to comment on any post.
#### Acceptance Criteria: I should be able to...
* Type a message into an input box
* Click a button to post that comment
* Receive error messages if I type too many characters or if it's a whitespace comment
* See my message on the post after it goes through

### READ
> As a logged in user, I want to read comments that users have made on any post.
#### Acceptance Criteria: I should be able to...
* See the comment poster's username, profile picture, and the comment itself along with how long ago the comment was posted

### DELETE
> As a logged in user, I would like to delete any comment that I've made.
#### Acceptance Criteria: I should be able to...
* Click a button on my message that will pop up a confirmation before completely deleting the comment
* Cancel or confirm deletion
* See my comment disappear after deletion

### EDIT
> As a logged in user, I would like to edit any comment that I've made.
#### Acceptance Criteria: I should be able to...
* Click a button on any comment I've made that will allow me to change the text of my comment
* Click a button to save the comment and a button to cancel and revert to the already existing text
* See my comment text change if I save the new text

## 3. POST LIKES
### CREATE
> As a logged in user, I want to "like" a post so that I can engage with other users.
#### Acceptance Criteria: I should be able to...
* Click a like button on any post
* See visual confirmation that I liked the post (or if the like didn't go through)

### READ
> As a logged in user, I want to see the amount of likes on each post so that I can behave like a conceited ape.
#### Acceptance Criteria: I should be able to...
* See an accurate like count on every post
* See that I've liked a particular post or not

### DELETE
> As a logged in user, I want to unlike a post that I've previously liked.
#### Acceptance Criteria: I should be able to...
* Click the like button on any post that I've liked already to remove that like
* See visual confirmation that I've removed my like



## 4. FOLLOWS
### CREATE
> As a logged in user, I want to follow other users so that I can see their posts in my feed.
#### Acceptance Criteria: I should be able to...
* Click a 'follow' button that adds me as a follower of the other user
* See visual confirmation that my follow went through
* See my account in their 'followers' list and see them in my 'follows' list

### READ
> As a logged in user, I would like to see myself and other user's follow and following count.
#### Acceptance Criteria: I should be able to...
* Go to a user's page and see the number of followers they have and how many people they're following
* See my follow/following count on my profile page

### DELETE
> As a logged in user, I would like to remove myself as a follower from someone I'm already following
#### Acceptance Criteria: I should be able to...
* Click an 'unfollow' (this will be the same button pressed to follow) button that will remove me from the user's followers and remove them from my follows
* See the respective followers/following count decrease
