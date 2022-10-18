# ## Project Scope:

## Create a "Craigslist Lite".
Example video shared on Fullstack workshop :[https://www.youtube.com/watch?v=CmlaOaLczIc](https://www.youtube.com/watch?v=CmlaOaLczIc)
API: [https://strangers-things.herokuapp.com/api/](https://strangers-things.herokuapp.com/api/)

Create Unauthenticated and authenticated user to access Posts. 

Unauthenticated Users:
- may see posts
- may create an account with username and password
- sign in once account created
- cannot modify, delete, or create new posts until account is made and sign in is verified

Authenticated Users:
- Create a new post, delete, or modify a post they wrote
- cannot delete posts if they are not the author
- Send a message to the post authors
- cannot send a message to themselves
- see all messages incoming from active posts
- See messages they've received in a special view

**Upon start up, the following information is rendered:**
1. A main page with a header reading "Log In" and a centered submit form that allows the user to login with username and password. A button declares "Log In" which invokes the user's profile page.
2. There is a Header which reads Stranger's Things, and separate links which navigates the user to a Home page, Posts, and Log In.
3. The route on the url changes synchronous to the nav page selected (/home, /posts, /profile, /logout)

**Profile**
After the user logs in with their unique tokens, there is a message prompt which states whether the login was successful. 
The URL also updates with the route of the profile component, i.e. "https://localhost:30000/profile" or "https://localhost:30000/'POST_ID'"
The Profile page contains messages and posts with attributes to modify create and delete posts.

**Posts**
New posts can be created upon submit, with a Header for "Add New Post" and a "Create" button. Form inputs include Title, Description, Price, and location. Not all inputs need to be filled in order to create post. Pop up window states post was successful with input of Title.
A search form can be submitted to filter posts via matching keyword i.e. search "pups" that matches post description.
If user selects on a single post, there are buttons to delete post or edit (optional).

Components potentially used:
Home, Header, Register, Log in/Log Out, Profile, Posts, Single Post, Messages

It may be an opportunity to add a loading spinner component in the parent CSS.
Resource for loading spinner in React: [https://contactmentor.com/how-to-add-loading-spinner-react-js/](https://contactmentor.com/how-to-add-loading-spinner-react-js/)







