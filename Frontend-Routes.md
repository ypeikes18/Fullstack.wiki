# Frontend Components

* Root
  * App
    * `NavBar` 
      * `Logo`
      * `SearchBar`
      * `Options` Note: this will contain 'Sign in' and 'Start writing' buttons if 
         user is not logged in. If the user is logged in it will contain their user icon.
    * [Main Component]
    * `Footer` (will differ between splash page and other pages)
    

## Main Component

* `/`
  * `SplashPage`
    * `FeaturedPosts`
    * `BlurbsIndex`
      * `Blurb`
    * `RevenueCalculator`
* `/login`
  * `UserInfoForm`
* `/signup`
  * `UserInfoForm` (Same as logging in for the first step but contains an additional step)
* `/signup/info`
  * `SignUpForm` 
* `/blogs/:blogId`
  * `LastPostPreview`
  * `BlogNavBar`
  * `PostsPreviewsIndex`
    * `PostPreview`
* `/blogs/:blogId/dashboard` (Only accessible if the logged in user is the owner of the blog)
  * `LastPosts`
  * `PostsIndex`
  * `Buttons`
  * `Drafts`
  * `Resources`
* `/blogs/:blogId/newPost` (Only accessible if the logged in user is the owner of the blog)
  * `newPostForm`
* `/posts/:postId`
  * `Post` Note: Posts can be truncated for non-subscribers
    * `PostBody`
    * `likes`
    * `CommentsIndex`
      * `Comment`
    * `BlogNavBar`
    * `PostsPreviewsIndex` 
      * `PostPreview`
* `/posts/:postId/edit` (Only accessible if the logged in user is the owner of the blog)
  * `newPostForm` (Same form as creating a post but is populated with the posts existing content)




 