## 3rd Feb - 19th Feb


|Target Release| Incremental demos|
|--------------|------------------|
|Document Status | Draft |
|Document owner | Innocent Amadi |
|Primary stakeholder | A member of the PR team |
|Designer | Unassigned |
|Developers | Sofien, Chineze, Rolake, TJ |
|Senior Engineer | |
|Target Release Date | 29th June, 2017 |
| Tech Team Lead | Sofien |


## Goals

Build a page to show the curriculum to the rest of the world.


## Background and strategic fit

Teencode is a movement whose vision is the widespread adoption of Programming in Secondary schools in Africa. By inviting visitors to read our stories on our blog, we can show people the mission we believe in, the value we are adding and the gratitude we are receiving. 🙂


## Assumptions (Product and Dev)
* The PR team is ready with writers to populate the blog with stories


## Requirements

**Link to Assets and Mockups** => [Google drive](https://drive.google.com/drive/u/0/folders/0B8iGR6d1tMTCa01va2wzblVhZ28)

|# | Title | User Story | Details | Notes |
|---|---|---|----| --- |
|1. |User can visit ‘/blog’ route and view an empty page. | As a user, I can visit the ‘/blog’ route and view an empty page.| <ul><li>Clicking the the blog link on homepage takes user to an empty page showing only teencode header and footer</li></ul>| |
|2. |User can visit the blog page and view a static page showing dummy list of stories | As an user, when I visit the ‘/blog’ route then I should see view a static page showing a list of dummy stories | When the blog page is displayed, a user can still click on on of the title of a story (the regular link effects still work), but the link takes the user nowhere | |
|3. |User can visit the `/blog` page and view a dynamic page showing a list of stories as updated from the backend. | As a user, when I visit the ‘/blog’ route, then I should see a page showing the stories as represented on the backend. | <ul><li>User can see the stories as it appears in the database</li></li>. |Backend is ready to respond with a list of stories. |
|4. | User can log into rails admin as editor | As an user, I can visit the admin page and log into the app as an editor. | <ul><li>Editor can see parts of rails admin that is required to publish a post.</li><li>Admin can do everything an editor can do</li>| Discuss with TTL and Senior Engineer the best way to go about this.|
|5. | Editor can log into rails admin and CRUD on curriculum | As an Editor, I can log into rails admin and CRUD blog stories | <ul><li>Editor can create create a blog story</li> <li>Admin can view a blog story</li> <li>Admin can update or delete a blog story</li></ul> | Discuss with TTL and Senior Engineer the best way to go about this. |
|6. |User can visit the `/blog/:id` page and view a static page showing a dummy story | As an user, when I visit the ‘/blog/:id’ route then I should see view a static page showing a dummy story as represented on the mockup | <ul><li>Feature image is shown. </li><li>Everything but `Disqus` is statically implemented</li></ul> | |
|7. |User can visit the `/blog/:id` page and view a dynamic page showing a list of stories as updated from the backend. | As a user, when I visit the ‘/blog/:id’ route, then I should see a page showing the stories as represented on the backend. | <ul><li>User can see the story as it appears in the database</li></li>. |Backend is ready to respond with data on a single story. |
|7. |User can visit the `/blog/:id` page and comment on a story with `Disqus`. | As a user, when I visit the ‘/blog/:id’ route, then I should see a comment section powered by `Disqus` that allows me add a comment. | <ul><li>User can add/edit or delete a comment</li><li>User can view comments on a story</li></ul>. |Backend is ready to respond with data on a single story. |
|8. |User can visit the `/blog/:id` page and share a story on facebook or twitter. | As a user, when I visit the ‘/blog/:id’ route, then I should see a facebook and twitter icon that allows me share stories | <ul><li>Share icons should be placed as directed by mockup</li></ul>. |Backend is ready to respond with data on a single story. |

## Mockups

### `/blog` - Desktop view

[[images/Blog page - Desktop.png]]

![](https://lh3.googleusercontent.com/Np3zxaPshp3uCG8nTVQo6weqyjRkFj-hdu4M3K-eZIK-n3v5eke9cluHMkOx4XVG04UvVQURU--cSfs=w2338-h1674-rw)

### `/blog` - Mobile view

![](https://lh3.googleusercontent.com/jeLg4_b4GkA1SpIAEvNROLuXq61DrLyotuU24ARcKHPXe4IfObjuv_H6WGo74c_N4wAMVnxIauWn1G0=w2572-h4118-rw)

### `/blog/:id` - Desktop view

![](https://lh6.googleusercontent.com/Ap7bY3FLxf4Xasyj_fmpAPWOusKms692Fvl7LtnHLc85GKDD15nZShzLS6H_doiyQ-1uQXP9gg8IYO4=w1132-h1674-rw)

### `/blog/:id` - Mobile view

![](https://lh6.googleusercontent.com/mMNaT9nGvKh-YyZzkVAMMT2ZK54nFv6IZmeMnwsLBfz1jL9J9XapP2tzNSVqo0LLc7vMbR2GlKObTGg=w1132-h1674-rw)