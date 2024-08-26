Welcome to the NEPAccess software documentation wiki!

# Table of Contents
1. [Document collection:](https://github.com/NEPAccessProject/documentation/wiki/Document-collection) A step-by-step guide to collecting new documents from the Environmental Protection Agency.

# NEPAccess Project Web Application 2.0
## Technologies Used
* React Typescript App based on VUE
* Material UI Library (MUI)
* Cypress for E2E Testing
## Overview
After a careful review, it became clear that the existing frontend architecture the system was built "organically" hence some major issues were baked into the system.  The flow of data relied on the backend to return all records on the first request, then filtering and paginating on the data initially retrieved. This might of worked for smaller record set but it is not tenable with a growing set of records and exposed metadata and that to be refactored.

Hence it was decided to rewrite the existing platform in a way that can be enhanced in the future with additional features.  The goal of project was to replace the existing frontend with feature parity and then enhancing it with a Dashboard and other features we wanted to offer.  Unfortunately the project was put on hold due to a lack of funds and at the time of writing the V2 frontend was just entering Data

## Database
    The database is a MySQL database called nepaccess, it stores metadata and the text from NEPA documents in plain text.  At this time the database most be hosted on the same server as it Spring Backend in order to allow Spring to call the DB internally using 127.0.0.1.

## Backend Architecture
    **The installation instructions for the Backend can be found in the README.md file in the backend repository located at [https://github.com/NEPAccessProject/NepAccessFront-v2]
## Frontend Architecture
    **The installation instructions for the Backend can be found in the README.md file in the backend repository located at [https://github.com/NEPAccessProject/nepaBackend]
## Known bugs
    ** Issue with pagination with filters.  Currently paging
    1, Additional testing and Cypress tests are needed for working with multiple filters and edge cases like the user adding or removing filters while viewing a filtered and paginated result set.
    2, Sometimes the map is missing the polygons for a result set, not sure why it's probably a timing or side effect issue.
## Pending Features
    1, The number one feature we wanted to add is the ability to preview PDFs associated with a process or a single document. The ability to preview should be limited to logged in users since the same is required for downloading the files.  Currently, the frontend is wired for displaying PDFs associated with a process and allowing them to also preview other documents tied to the process. 
    
    The frontend code for the feature is complete however one major change is still required on the Backend platform. Currently we have endpoints that expose files but for downloads only by registered users.  However for the preview we will need some sort of proxy that takes the process id and auth token and returns a link that can be showed in preview.
    Take a look at https://stackoverflow.com/questions/35480463/spring-display-pdf-file-in-browser-instead-of-downloading 
    2, The ability to save searches to an account. Would allow users to save a searches so they can reuse them in the future.
    3, Reporting Dashboard, features TBD.


## Importing Documents
Additional NEPA documents can be imported via the admin section.  Login as an admin and in the admin menu go to "Import New Documents".  The import has two steps, uploading files and extracting their content and uploading associated metadata.

```IMPORTANT```
Always create a backup of the production database before starting an import so it's possible to roll back a bad import.  Also, verify that upload works in a local / dev enviroment before uploading to the production database.

### Importing MetaData

### Importing PDFS

### Troubleshooting
1, Imported metadata is visible but files are missing.

2, Metadata is not appearing in search results.

## Backend Architecture
    **The installation instructions for the Backend can be found in the README.md file in the backend repository located at [https://github.com/NEPAccessProject/NepAccessFront-v2]
## Frontend Architecture
    **The installation instructions for the Backend can be found in the README.md file in the backend repository located at [https://github.com/NEPAccessProject/nepaBackend]
## Known bugs
* Issue with pagination with filters. Currently, pagination causes the filter(s) to be lost, the useEffect calls will need to be debugged to see why it's not firing correctly.
* Responsive design

## Pending Features
    * The number one feature we wanted to add is the ability to preview PDFs associated with a process or a single document. The ability to preview should be limited to logged-in users since the same is required for downloading the files.  Currently, the frontend is wired for displaying PDFs associated with a process and allowing them to also preview other documents tied to the process.
* Responsive breakpoints need to be worked over since a lot has changed after the creation of the layout structure.
    
    The frontend code for the feature is complete however one major change is still required on the Backend platform. Currently, we have endpoints that expose files but for downloads only by registered users.  However, for the preview, we will need some sort of proxy that takes the process ID and auth token and returns a link that can be shown via a temporary link, that cannot be reused.
    Take a look at https://stackoverflow.com/questions/35480463/spring-display-pdf-file-in-browser-instead-of-downloading


