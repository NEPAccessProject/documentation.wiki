Welcome to the NEPAccess software documentation wiki!

# Table of Contents
1. [Document collection:](https://github.com/NEPAccessProject/documentation/wiki/Document-collection) A step-by-step guide to collecting new documents from the Environmental Protection Agency.

# Nepaccess Project Web Application


## Overview
The NEPAccess project's web application (web app) exists to assist users in finding and accessing NEPA documents using structured and natural language filters.  The application has four major components: 
A MySQL Database to persist metadata. A browser client/frontend using the React framework and Typescript. The interaction between the client and the database are handled via APIs using JAVA's Spring Framework.  Additionally, the backend houses the Natural Language Query functionality using the NHibernate and Lucene libraries.
## Architecture
<img width="997" alt="NEPAccess System Architecture" src="https://github.com/user-attachments/assets/2c52f2d6-2a72-42aa-96a2-e8af9aa13882">


# NEPAccess Project Web Application 2.0
After careful, review it became clear that the existing frontend architecture of the system was built "organically" hence some major issues were baked into the system.  The flow of data relied on the backend to return all records on the first request, then filtering and paginating on the data initially retrieved. This might of worked for a smaller recordset, but it is not tenable with a growing set of records.

Hence it was decided to rewrite the existing platform in a way that can be enhanced in the future with additional features.  The goal of project was to replace the existing frontend with feature parity and then enhancing it with a Dashboard and other features we wanted to offer.  Unfortunately, the project was put on hold due to a lack of funds and at the time of writing the V2 frontend was just entering the Beta phase.  A preview server was setup on the dev server lamb.sbs.arizona.edu at the URL [https://app.nepaccess.org/]

## Database
    The database is a MySQL database called NEPAccess, it stores metadata and the text from NEPA documents in plain text.  At this time the database most be hosted on the same server as it Spring Backend in order to allow Spring to call the DB internally using 127.0.0.1.  Backups are shipped of the server but available by contacting 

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


