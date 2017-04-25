## 18th April - 25th April 2017


|Target Release| Incremental demos|
|--------------|------------------|
|Document Status | Draft |
|Document owner | Innocent Amadi |
|Primary stakeholder | Adeleke |
|Designer | Unassigned |
|Developers | Sofien, Chineze, Mayowa, Kolawole, Lekan |
|Senior Engineer | |
| Tech Team Lead | Sofien |


## Goals

Make it as easy as possible for people to both contact us and give us feedback


## Background and strategic fit

Teencode is a movement whose vision is the widespread adoption of Programming in Secondary schools in Africa. To connect with more people/institutions, we need to make it as easy as possible for people to reach us. 🙂


## Assumptions (Product and Dev)
* We have an email we can receive messages from.
* We have a slack feedback channel we can direct feedback to


## Requirements

**Link to Mockups** => [Google drive](https://drive.google.com/drive/u/0/folders/0B8iGR6d1tMTCSmZQOGJZbEw0RVE)

**Flowchart** => [Contact/feedback flow](https://drive.google.com/a/andela.com/file/d/0B8iGR6d1tMTCUExIZ1NPMXZIZlE/view?usp=sharing)

|# | Title | User Story | Details | Notes |
|---|---|---|----| --- |
|1. |User  visit the homepage and click on ‘/contact us’ on the homepage. | As a user, I can visit the `/contact us` route and view an empty page.| <ul><li>`Contact us` navbar link look identical to other links </li><li>Route should reflect the `/contact us`</li></ul>| |
|2. |User can visit the '/contact us' route and view a static page matching mockup | As an user, when I visit the ‘/contact us’ route then I should see a static page that matches mockup | <ul><li>Static page contains dummy form</li></ul> | |
|3. |User can fill the `/contact us` form and submit to send an email to teencodeafrica@gmail.com | As an admin, when a user fills the form on ‘/contact us’ route and click submit, then I should see an email matching specified template delivered to teencodeafrica@gmail.com | <ul><li>Email gets delivered</li><li>Email delivered matches template specified.<li>Toast message gives user feedback that message has been sent.</li></ul>. |Team lead (Sofien) has access to the teencode email. |
|4. | User can see floating feedback button on scroll and link to give feedback on footer | As an user, when I visit the landing page and scroll, then I can see a floating button to give feedback. When I scroll to the bottom, the button vanishes and I see a link to give feedback on the footer. | <ul><li>Floating button appears only on scroll and vanishes as footer is scrolled into view.</li><li>Link to feedback form exists on footer and matches mockup</li></ul>| |
|5. | User can click on feedback button and feedback footer link and be taken to a page to give feedback | As a user, when I click on the feedback button or feedback link on footer, then I should be taken to a page to give feedback | <ul><li>Page should match mockup.</li> <li>Page should be static. </li><li>Validations should be put in to ensure user doesn't submit empty form as specified in the mockups </ul> | |
|6. | User can fill out and submit feedback | As a user, when I submit a feedback, then I should be shown a success message if the operation was successful. | <ul><li>User can submit feedback once validations pass</li> <li>User can see a success/failure feedback depending on whether the operation is successful or not </li><li>Admin can see an email showing the user feedback.</ul> | Assigned developer has access to teencode email.|
|7. | User can see a friendly message giving feedback on success/error when submitting a message | As a user, when I submit a feedback, then I should be shown a success message if the operation was successful or an error message if it isn't. | <ul><li>Success and error page match mockup (see attachment)</li> <li>Success and error page can only be accessed when a form has been submitted (and not directly).</li><li>Closing the success or error page takes user back to homepage.</ul> | |