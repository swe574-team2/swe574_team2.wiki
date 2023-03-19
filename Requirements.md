## Functional Requirements

### Registration and Login

* As a user, I want to register by choosing my own credentials, so that I can use the application.

* As a user, I want to login to the application, so that I can access my personal space.

* As a user, I want to logout from the application, so that I can be sure someone else using the same computer cannot access my private space.

* As a user, I want to be able to set my password if I forget it, so that I can keep accessing my personal space.

### User

* As a user, I want to access my profile, so that I can change my username, email address and profile picture.

* As a user, I want to follow the desired users on the platform, so that I can see their posts on my personal space.

* As a user, I want to unfollow the desired users on the platform, so that I will not see their posts on my personal space.

* As a user, I want to filter out the posts of a specific user, so that I can see the posts of desired user in a grouped way.

### Posts

* As a user, I want to write a post, so that I can share an information with other users about the topic I want.

* As a user, I want to edit any post that I have shared in the past, so that I can correct the content of my post.

* As a user, I want to delete any post that I have shared in the past, so that I can remove a content that I don't want to be present.

* As a user, I want to add external web urls to my posts, so that my posts can direct users of the platform to the related content.

* As a user, I want to edit external web urls of my posts, so that I can change the url if I made a mistake or I found a more appropriate web page.

* As a user, I want to add some tags for my posts, so that my posts can be filtered out by specifiying the tags on it.

* As a user, I want to edit tags of my posts, so that my posts can be filtered out by specifiying the desired tags on it.

* As a user, I want to save a specific post, so that I can take a look at it later.

* As a user, I want to unsave a specific post, so that I can keep my saved posts space neat.

* As a user, I want to see the preview of the shared urls on the platform, so that I can see if the link will direct me to a web page that is worth visiting.

* As a user, I want to give my comments to the desired posts, so that others can see my opinion about the topic.

* As a user, I want to be prompted when I try to share a link which has already been shared in “the same space”, so that I can decide if I still want to share it or not.

* As a user, I want to have Yes or No options when I am prompted about if I want to share the “duplicate” link or not, so that I can decide if it is still valuable to share it or not

### Posts - Yeni

1. A post shall mandatorily have a title, link and description.

1. A post shall optionally have an image.

1. If the post doesn’t have an image, there shall be no default image in the post.

1. A post shall belong to one or more spaces (it shall belong to at least one space).

1. In the post’s preview; the title, link and description of the post doesn’t have to be shown in full if they’re too long.-------

1. Title, link and description of the post shall be shown in full in the post’s own page.--------

1. If available, the post should show a preview of the page when the cursor is hovered over the post’s link.

1. A post shall have descriptive or informative tags (Wikidata entities).

1. When clicked on the post’s link, the post shall redirect to the linked webpage.

1. A post shall be liked or commented by other users based on the space policy and post owner’s preferences.

1. A post shall be posted publicly to a space, or be kept private in the post owner’s personal space.

1. A post shall be added to favorite posts.

1. A post and its different parts (image, parts of image, link, title, description etc.) shall be annotated.

1. A post shall not be edited once posted.

1. A post shall be deleted by its owner.

1. A post shall be deleted by space owner or moderators based on the space policy.

1. As a user, I want to be prompted when I try to share a link which has already been shared in “the same space”, so that I can decide if I still want to share it or not.

1. As a user, I want to have Yes or No options when I am prompted about if I want to share the “duplicate” link or not, so that I can decide if it is still valuable to share it or not

#### Tags

-Users should be able to create two types of tags: descriptive and informative.

-Users should be able to create their informative tags while posting a new link. Users should be able to provide a name for the tag.

-Users must be able to create informative tags such as 'to watch', 'interesting', 'good quality', 'needs improvement', etc.

-Users should be able to associate multiple tags, both descriptive and informative, with each link they post.

-Descriptive tags should be created via Wikidata, and users should be able to search and select tags from the existing Wikidata database.

-The system must provide auto-completion suggestions for tag names based on the keywords entered by the user.

-The system should be scalable to handle increasing numbers of users and tags in the future.

-The system should be reliable and ensure that all tags are accurately associated with the corresponding links.

-The system must store the tag name, tag type, and associated links for each tag created by a user.

### Space and Homepage

* As a user, I want to see the posts of the users that I follow, so that I will not be distracted by the posts that I am not interested in.

* As a user, I want to see the posts recently shared by all users, so that I will be able to catch up with the popular topics.

* As a user, I want to filter out the posts of a specific user, so that I will be able to see the desired user's posts in a grouped way.

* As a user, I want to reach my saved posts, so that I don't forget something important for me.

* As a user, I want to filter out the posts with respect to a desired tag, so that I will be able to see the posts about similar topics together.

* As a user, I want to search for the posts including a desired keyword, so that I will be able to filter out the posts having a specific keyword.

* As a user, I want to see other's comments on the shared posts, so that I can read what others think about the topic.

* As a user, I want to like / unlike a post, so that I can encourage other users about sharing valuable content and enable users of the platform to be aware of valuable sharings.

## Recomandations

* The user should be able to see recommendation in a seperate page.

* The user should be able to see recommendation with the same **qualities** as posts. ---------

* The user should be able to like and comment on recommendations.-----------

* The system should be able to recommend posts which are liked by connections of the user.

* The system should list posts according to their liked counts.

*** The system should be able to generate recommendations quickly and accurately. ----------**

* The system should be able to handle peak usage times and be available to ensure a smooth user experience ----------


Badge

1-	Badges must be earned at the space level.
2-	Users can earn badges in the categories of "the owner of the most liked post", "the person who shared the most posts", "the person whose post was recorded the most".
3-	Each badge must have an icon.
4-	A user should be able to have more than one badge.
5-	A user should be able to earn badges in different spaces.
6-	Badges earned by the user should be displayed on the profile page next to each space name they have joined.
7-	When clicking on each of the badges that a user has won, all posts that earn this badge should be displayed in the relevant space.
8-	“The most liked post” in a space should be displayed with an icon right next to the post title.
9-	 If the badge of “the most liked post” changes, this badge should be transferred to the other post and the owner of the post the day following the day the title is deserved.
10-	The user who lost the "Owner of the most liked post" badge should be able to have this badge, which turns into a black and white icon, for 5 more days.
11-	The post that lost the badge of “the most liked post” should be able to have this badge, which turns into black and white, for 5 more days
12-	“The most saved post” in a space should be displayed with an icon right next to the post title.
13-	 If the title of “the most saved post” changes, this badge should be transferred to the other post and the owner of the post the day following the day the title is deserved.
14-	The user who lost the badge of the owner of “the most saved post” should be able to have this badge for 5 more days with a black and white icon.
15-	The post that lost the badge of “the most saved post” should be able to have this badge for 5 more days with a black and white icon.
16-	The title of “the person who shares the most posts” should be given by looking at the data of the last 20 days.
17-	If the badge of “the person who shares the most posts” changes, this badge should be given to the other post owner the day after the badge is deserved.
18-	If the user loses the badge of “the person who shared the most posts”, this badge should stay for 5 more days with the black and white icon.
19-	If a user receives a complaint and these complaints are approved, their badge in the relevant space should be revoked.



## Non-functional Requirements

* Passwords shall be kept encrypted in the database, so that anyone cannot reach users' passwords even if a data leak occurs.

* The application shall be dockerized, so that it can be deployed and run on any platform easily.

* The application shall be deployed to cloud and assigned a public IP, so that it can be reachable over the internet.

* Error logs shall be tracked in the system, so that the developer can investigate any problem that occurs in the system.

* Register, login, post counts shall be reachable, so that the succeess of the the app can be tracked.

* Annotations on posts shall be made in W3C Web Annotation Data Model.

* Informative tags on posts should use Wikidata entities as tag names.