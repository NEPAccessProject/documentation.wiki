# NEPAccess Project Web Application 2.0
## Technologies Used
* React Typescript App based on VUE
* Material UI Library (MUI)
* Cypress for E2E Testing
## Overview
After a careful review, it became clear that the existing frontend architecture the system was built "organically" hence some major issues were baked into the system.  The flow of data relied on the backend to return all records on the first request, then filtering and paginating on the data initially retrieved. This might of worked for smaller record set but it is not tenable with a growing set of records and exposed metadata and that to be refactored.

Hence it was decided to rewrite the existing platform in a way that can be enhanced in the future with additional features.  The goal of project was to replace the existing frontend with feature parity and then enhancing it with a Dashboard and other features we wanted to offer.  Unfortunately the project was put on hold due to a lack of funds and at the time of writing the V2 frontend was just entering a beta phase.  The beta environment can be found at [https://beta.nepaccess.org].

## Database
    
The database is a MySQL database called nepaccess, it stores metadata and the text from NEPA documents in plain text.  At this time the database most be hosted on the same server as it Spring Backend in order to allow Spring to call the DB internally using 127.0.0.1.

## Backend Architecture

2: Backend Spring Boot API
## Technologies Used
* JAVA Spring MVC V2.X
* Lucene
* Hibernate

Can get the source or git pull from https://github.com/NEPAccessProject/nepaBackend but if you don't already have the source things could get tricky;
- application-prod.properties and SecurityConstants.java are not committed, due to storing credentials/sensitive data. 
- If the database address/port/credentials change or the email service changes, may need to alter in application.properties spring.datasource URL, username, password, or the spring.mail properties. To move the Lucene index files, hibernate.search.backend.directory.root= and the like must point at the correct directory.


Will need gradle 5+ installed. Run:
gradle build
(.\gradlew build for windows)
this should produce a .war file for serving, under build/libs/


3: Express/node service for filehandling (uploading, some processing):
- Probably also needs npm and node
for express_uploader.js:

- Only need to run this once:
npm i 

- PM2 option:
Navigate to the folder containing express_uploader.js, which should have also contain a folder called "test" containing the relevant files (PDFs for EIS documents). This folder can only be renamed if you also change it inside express_uploader.js, as well as inside the NEPAccess backend for the download logic that the folder is also tied to.

pm2 start express_uploader.js
pm2 save

- Checking it worked:
pm2 monit
pm2 logs
pm2 list

- It's a Node server using the Express framework, and it's hardcoded to run on port 5309

-- For slightly more security, it verifies passkey against backend API, just in case it's reachable publicly (this wouldn't be ideal)
-- Running manually to test it would just be running a command like node express_uploader.js. pm2 is an optional approach; just ensure it runs automatically and is at least reachable internally on http on port 5309
-- if there's no package.json, note that the requirements you'll want to install from npm are (possibly not a complete list):
    "express": "^4.18.1",
    "extract-zip": "^2.0.1",
    "fs-extra": "^9.1.0",
    "multer": "^1.4.4",
    "serve": "^14.0.1"
	
	npm install express,fs-extra,multer,serve
--- because it's all on the same VM now, this entire service could be refactored out by moving all of the file handling logic to the Java backend


4: File downloads
The test/ folder with all of the downloadable files have to be served such that the backend knows where it is, and can hit it, to stream downloads to the user. The SecurityConstants.DB_ADDRESS value and perhaps others in any download route will need to point to whatever address/port this folder is hosted at. Alternatively, since things are now on the same VM, the Java code could be refactored to read directly from disk, and skip serving the file directory as a "server."


?: Admin
- For someone to have access to every admin tool built into the system (facilitated through the web interface pp), their role in the database has to be ADMIN - I think this can only be done with a sql query e.g. UPDATE `application_user` SET `role` = 'ADMIN' WHERE `application_user`.id = ###;. Admins can change user roles to anything except ADMIN, so while there's built-in functionality for adding curators, there's no official system functionality for making new full admins.

