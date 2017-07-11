Welcome to the Makestagram wiki!
## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
Allow users to share photos

#### Audience
People with no life

#### Experience
As a self-conscious Makestagram user, I want to post photos where nobody can see them so I don't feel embarrassed.

[Back to top ^](#)

---

### Technical

#### Screens
* Home screen for timeline
* Find friends screen that doesn't have any other users to show
* Photo selection screen to post photos
* Login/Signup screen to make or login to an account
* Create username screen so users can identify you

#### External services
* Firebase
* Kingfisher

#### Views, View Controllers, and other Classes
* Views
  * PostImageCell for containing a photo
  * PostHeaderCell for displaying username
  * PostFooterCell for liking the photo and displaying post time
  * FindFriendsCell for following and unfollowing a user
* View Controllers
  * LoginViewController creates an account and moves to Create Username View Controller Scene
  * CreateUsernameViewController creates a username then moves to the home screen
  * HomeViewController displays all of the posts
  * FindFriendsViewController lists other users to follow/unfollow
  * MainTabBarController provides functionality to the tab bar
* Other Classes
  * Post class to structure a post
  * User class to define a user

#### Data models
* users
* posts
* postLikes
* following
* followers
* timeline

[Back to top ^](#)

---

### MVP Milestones


#### Week 1
_planning your app_
* Create user signup service and create main app views

#### Week 2
_finishing a usable build_
* Add photo posting functionality, liking, and photo storing

#### Week 3
* Add following functionality and finish app

[Back to top ^](#)