## 3rd Feb - 19th Feb


|Target Release| Incremental demos|
|--------------|------------------|
|Document Status | Draft |
|Document owner | Innocent Amadi |
|Primary stakeholder | Ruth Ogendi (for the curriculum team) |
|Designer | Unassigned |
|Developers | Sofien, Chineze, Rolake, TJ |
|Senior Engineer | |
| Tech Team Lead | Sofien |


## Goals

Build a page to show the curriculum to the rest of the world.


## Background and strategic fit

Teencode is a movement whose vision is the widespread adoption of Programming in Secondary schools in Africa. Though we might not be able to reach all schools, we hope sharing the curriculum might inspire others to either use our curriculum or improve on it and adopt. 🙂


## Assumptions (Product and Dev)
* The curriculum is ready (at least the main parts)
* The curriculum have passed through Andela’s learning department and gained approval.
* Developers have access to the approved curriculum.


## Requirements

**Link to Mockups** => [Google drive](https://drive.google.com/drive/u/0/folders/0B8iGR6d1tMTCRmJzc25uQ0lfNEU)

**Actions flow charts** =>

**System architecture overview =>**

**UML Diagram =>**

|# | Title | User Story | Details | Notes |
|---|---|---|----| --- |
|1. |User  visit the ‘/curriculum’ route and view an empty page. | As a user, I can visit the ‘/curriculum’ route and view an empty page.| <ul><li>Clicking the the curriculum link on homepage takes user to an empty page showing only teencode header and footer</li></ul>| |
|2. |User can visit the curriculum page and view a static page showing dummy curriculum | As an user, when I visit the ‘/curriculum’ route then I should see view a static page showing dummy curriculum | When the curriculum page is displayed, a user can still click on on of the curriculum topics listed (the regular link effects still work), but the link takes the user nowhere | |
|3. |User can visit the `/curriculum` page and view a dynamic page showing the curriculum as updated from the backend. | As a user, when I visit the ‘/curriculum’ route, then I should see a page showing the curriculum as represented on the backend. | <ul><li>User can see the curriculum as appears in the database</li></li>. |Backend is ready to receive curriculum requests. |
|4. | Admin can log into rails app | As an admin, I can log in and out of a full-stack rails app | <ul><li>Full stack rails app is setup.</li><li>Admin can log into rails app</li><li>Admin can log out of rails app</li> </ul>| Discuss with TTL and Senior Engineer the best way to go about this.|
|5. | Admin can CRUD on curriculum | As an Admin, I can CRUD on curriculum topics arranged according to weeks. | <ul><li>Admin can create curriculum content for a week.</li> <li>Admin can view curriculum content.</li> <li>Admin can delete curriculum content</li></ul> | Discuss with TTL and Senior Engineer the best way to go about this. |
