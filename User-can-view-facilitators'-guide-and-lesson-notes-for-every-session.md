## 22nd Aug - 29th Aug


|Target Release| Incremental demos|
|--------------|------------------|
|Document Status | Draft |
|Document owner | Innocent Amadi |
|Primary stakeholder | Ruth Ogendi (for the curriculum team) |
|Designer | Unassigned |
|Developers | Sofien, Chineze, Azeez, Ezumezu, Mayowa |
|Senior Engineer | |
| Tech Team Lead | Sofien |


## Goals

Improve support for facilitators and students so every teencode session is uniform in expectation, easy to follow through by facilitators and actively encourages creativity, collaboration, positive competition and feedback


## Background and strategic fit

Teencode is a movement whose vision is the widespread adoption of Programming in Secondary schools in Africa. It’s STEM but for programming. By improving facilitator support, we hope that all Teencode sessions can become more uniform in what the students gain. This is one step in our vision of being able to track students progress.  🙂


## Assumptions (Product and Dev)
* The curriculum is already in production
* Facilitators’  guides for each course is available in a google doc
* Lesson notes for each course is available in a google doc.


## Requirements

**Link to Mockups** => _Google drive link would come here_

**Actions flow charts** =>

**System architecture overview =>**

**UML Diagram =>**

|# | Title | User Story | Details | Notes |
|---|---|---|----| --- |
|1. |User  visit the `/curriculum` page and see a two distinct links on each curriculum for `View facilitators' guide` and ``View lesson notes` that link to google docs | As a user, I can visit the `/curriculum` route and view two links for every curriculum: `View facilitators` guide and `View lesson notes`. When I click on either, I should be taken to corresponding google docs.| <ul><li>Add links as shown on the mockup.</li></ul>| |
|2. |User can click on `View facilitators’ guide` and be taken to a static page on `workshop/:id/facilitators-guide` | As an user, when I click on the the `View facilitators’ guide` link on the curriculum page then i should see a static page that matches mockup | Static page should match mockup| |
|3. |User can visit the `/workshop/:id/facilitators-guide` page and view a dynamic page showing the workshop as updated from the backend. | As a user, when I visit the `/workshop/:id/facilitators-guide` route, then I should see a page showing the facilitators guide for the workshop having that :id | <ul><li>User can see the facilitators-guide for a  specific workshop</li></li>. |Backend is ready to receive facilitator guides requests. |
|4. | Admin can CRUD facilitator guides for a specific workshop | As an Admin, I can CRUD facilitators guides for a specific workshop. | <ul><li>Backend structure for response should be defined on ticket.</li></ul>| Discuss with TTL and Senior Engineer the best way to go about this.|
|5. | Admin can CRUD lesson notes | As an Admin, I can CRUD lesson notes for every workshop. | <ul><li>Backend structure for response to lesson notes request should be defined on ticket.</li> <li>Admin can view curriculum content.</li></ul> | Discuss with TTL and Senior Engineer the best way to go about this. |
|6. | User can click on `View facilitators’ guide` and be taken to a static page on `curriculum/:id/lesson-notes` | As an user, when I click on the the ‘View facilitators’ guide’ link on the curriculum page then I should see a static page that matches mockup. | <ul><li>Static page should match mockup.</li></ul> | |
|7. | User can visit the `/curriculum/:id/lesson-notes` page and view a dynamic page showing the workshop as updated from the backend. | As a user, when I visit the `/curriculum/:id/lesson-notes` route, then I should see a page showing the facilitators guide for the workshop having that :id | <ul><li>User can see the facilitators-guide for a  specific workshop.</li></ul> | Backend is ready to receive facilitators guide requests |
|8. | User can visit the `/curriculum/:id/lesson-notes`page and view a functional comment section powered by `disqus`. | As a user, when I visit the `/curriculum/:id/lesson-notes` route, then I should see a comments section powered by `disqus` | <ul><li>Disqus comment section is different for both dev and prod.</li></ul> |  |
|9. | User can visit the `/curriculum/:id/facilitators-guide` page and view a functional comment section powered by `disqus`. | As a user, when I visit the `/curriculum/:id/facilitators-guide` route, then I should see a comments section powered by `disqus` | <ul><li>Disqus comment section is different for both dev and prod.</li></ul> |  |


## Mockups

### `/curriculum` Lesson notes: Desktop

![](https://github.com/teencode-org/wiki/blob/master/images/user-can-view-facilitator-guide-and-lesson-note/curriculum%20page%20with%20facilitator%20guide%20links.png)

### `/curriculum/:id/lesson-notes` Lesson notes: Desktop

![](https://github.com/teencode-org/wiki/blob/master/images/user-can-view-facilitator-guide-and-lesson-note/lesson%20notes%20desktop.png)

### `/curriculum/:id/lesson-notes` Lesson notes: Mobile

![](https://github.com/teencode-org/wiki/blob/master/images/user-can-view-facilitator-guide-and-lesson-note/lesson%20notes%20mobile.png)