## 5th - 9th February 2018


|Target Release| Incremental demos|
|--------------|------------------|
|Document Status | Draft |
|Document owner | Chiemeka Alim |
|Primary stakeholder |  |
|Designer | Unassigned |
|Developers |  |
|Senior Engineer |  |
|Tech Team Lead |  |


## Goals
The data we have should be made useful to the user. This can be achieved in different ways from displaying that data, to exporting the data and even generate reports


## Background and strategic fit
We need to make good use of the data we've collected. There are a bunch of ways we can put that data to use as listed in the goals. 
Doing this shows the user how far we've come and can also help increase user's interest. This also helps when reporting to relevant stakeholders 🙂


## Assumptions (Product and Dev)
* Data to be displayed is present in the database
* Mockup of what is to be built should be available.


## Requirements
**Link to Mockups =>** _Google drive link would come here_

**Actions flow charts =>**

**System architecture overview =>**

**UML Diagram =>**

|# | Title | User Story | Details | Notes |
|---|---|---|----| --- |
|1. | User (non-admin/admin) has access to summarized dashboard | As a user, I can visit the [homepage](http://teencodeafrica.com/) or [About](http://teencodeafrica.com/about-us), scroll to the 'OUR GOALS FOR 2017' section and see a dashboard showing current data | <ul><li> Data currently showing is static. We need current up-to-date data being pulled from the database </li><li> We would make use of the current format, but would be displaying the number of students enrolled, the number of projects completed, the number of schools reached and the number of facilitators </li> | |
|2. | Admin user has access to detailed dashboard | As an admin, when I visit the backend, I should be able to click on 'View dashboard' and see a dashboard showing <ul><li> Data per school (mock-up tbd) </li><li> Number of students enrolled per month </li><li> Any other important data (tbd) </li></ul> | Certain things here are yet to be determined, and for now may be left to the developers discretion. | tbd => to be determined |
|3. | Admin user can export database records to a csv file | As an admin, when I visit the backend, I should be able to click on 'Export', select a format (we would use csv for now) and an excel sheet with said data would be downloaded to my device | | The structure -> visit backend -> click on 'Export' -> ... is subject to change |
|4. | Admin user can generate a report | As an admin, when I visit the backend, I should be able to click on 'Generate report' and a pdf file with said report would be downloaded to my device | <ul><li> Mock-up to be determined </li></ul> | The structure -> visit backend -> click on 'Generate report' -> ... is subject to change |