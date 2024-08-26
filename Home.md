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


# NEPAccess Backend Server

The NEPAccess project nepaBackend consists of the following components:
* A JAVA Spring MVC backend for serving data via REST using Gradle
* A MySQL database for the persistence and retrival of meta data on the same server as the tomcat9 instance.
* Hibernate to handle the extraction and fuzzy searching of extracted document contents, stored in the document text file
* Tomcat 9 for the production server although it's not required for a development environment.
* A UNC drive for the storage of PDF documents.
* The backend also host a small Node.js Express based app to handle fileupload and downloads

## Related Projects and Documentation
  * The React frontend client at the repo: https://github.com/NEPAccessProject/nepaccessFront-v2
  * Scrapeepa python script for extracting EPA documents at the repo https://github.com/NEPAccessProject/scrapeepa



# Required and Recommended Tools
* Installation of JAVA with openjdk version >= 18  (21.0.3 2024-04-16 has been verified to work)
* Node.js version >= 18, however grabbing the latest LTS version is probably the easiest.
* NPM or Yarn to install and boot the Node.js backend.
* VSCode or JetBrains IntelliJ for a IDE.
* In VSCode it is recommended to install the "Gradle for JAVA", "Debugger for JAVA", "Project Manager for JAVA" plugins.  IntelliJ should have similar functionality built in or as plugins, but I am not familiar with them.
* For testing and interacting with various backend endpoints "REST client" plugin in VSCode can make your life a lot easier without the need to rely on a UI used in other tools.

# Installation for development environments
* First checkout this repository
* Verify the MySQL is installed
* * Verify that the correct JAVA version is installed via:
 ```
JAVA --version
```
* Verify that gradle is installed and the installation path has been added to the PATH environment variable.

* Using a MySQL workbench or a similar tool to connect to the Production database and use the export data feature to grab a copy of the Production "nepaccess" database to use locally and restore it.
* Since the database is rather large sometimes it might be less error prone and quicker to use MySql CLI commands and SCP to download the database
    1, Connect to the server hosting the nepaBackend via SSH credentials that should be provided when an employee starts.
    2, Crete a database backup:
    ```
    mysqldump -u {USERNAME} -p —compress --max_allowed_packet=1024M nepaccess > nepaccess.sql
    ```
    3, From your development machine you can download the files via SCP:
    ```
        scp {your-user-name}:~/{filename-created-above}.sql 
    ```
    Like wise you can use the FileZilla client to download the files using a GUI.



## Development Environment Configuration
- Create a development branch from the main branch.
- application-prod.properties and SecurityConstants.java are not committed, due to storing credentials/sensitive data. Add the both to your .gitignore file!
- Once the MySql is installed and the nepaccess database restored locally. Update application.properties file spring.datasource URL, username, password, or the spring.mail properties. With the values from the MySql configuration
-- Configure the path for the Lucene index files via the hibernate.search.backend.directory.root property.  
-- Open Globals.java file and configure the various paths for Hibernate indexes, via the variables:
	-- TESTING_INDEX_DIRECTORY_PATH
    -- META_TESTING_INDEX_DIRECTORY_PATH
    --TEST_SUGGEST_PATH = "./media/data/nepaccess/LuceneSuggest";

I used the same values as production but suffixed with ../ so that the files are generated within a directory not inside the repo directory. For example the path used in production for the TESTING_INDEX_DIRECTORY_PATH variable "/media/data/nepaccess/DocumentText" becomes ".../media/data/nepaccess/"".  However, it is up to your preference.  Regardless verify that the all folders have been created, since the codebase does not create them at this time.



## Production Deployment

### Build the Project
You Will need gradle 5+ installed. After that you can Run:
```gradle build```
For windows:
```(.\gradlew build for windows)```
to produce the required .war file for serving, under build/libs/
### Deploying to Production
* The easiest way to deploy the .war file is by using FileZilla to upload it to the nepaBackend directory

## The nepaBackend File Upload Server Setup
Along side JAVA for the API endpoints the backend also consists a Node server using the Express framework  hardcoded to run on port 5309.  This service handles file uploads and downloads.

* Install Node.js and NPM or Yarn if it's not installed
* PM2 is used to monitor and restart the Node.js process, it must be installed globally via ```npm install -G PM2```


### Starting the File Upload Server
Navigate to the folder containing express_uploader.js, which should have also contain a folder called "test" containing the relevant files (PDFs for EIS documents). This folder can only be renamed if you also change it inside express_uploader.js, as well as inside the NEPAccess backend for the download logic that the folder is also tied to.

Start the script
```
pm2 start express_uploader.js
pm2 save
```

Commands to verift things are working:
```
pm2 monit
pm2 logs
pm2 list
```

Alternatively, in development environment you can use:
```
node  express_uploader_example.js
```
This will run the app but without rebooting the process after a crash.  You can also use debugging by adding the inspect argument: ```node inspect express_uploader_example.js```


-- if there's no package.json, note that the requirements you'll want to install from npm are (possibly not a complete list):
    "express": "^4.18.1",
    "extract-zip": "^2.0.1",
    "fs-extra": "^9.1.0",
    "multer": "^1.4.4",
    "serve": "^14.0.1"
Alternative you can run:
	```npm install express fs-extra multer serve```
*Note because it's all on the same VM now, this entire service could be refactored out by moving all of the file handling logic to the Java backend at some point.


4: File downloads
The test/ folder with all of the downloadables has to be served such that the backend knows where it is, and can hit it, to stream downloads to the user. The SecurityConstants.DB_ADDRESS value and perhaps others in any download route will need to point to whatever address/port this folder is hosted at. Alternatively, since things are now on the same VM, the Java code could be refactored to read directly from disk, and skip serving the file directory as a "server."

Will need gradle 5+ installed. Run:
gradle build
(.\gradlew build for windows)
this should produce a .war file for serving, under build/libs/


?: Admin
- For someone to have access to every admin tool built into the system (facilitated through the web interface pp), their role in the database has to be ADMIN - I think this can only be done with a sql query e.g. UPDATE `application_user` SET `role` = 'ADMIN' WHERE `application_user`.id = ###;. Admins can change user roles to anything except ADMIN, so while there's built-in functionality for adding curators, there's no official system functionality for making new full admins.
## Known bugs
    * Issue with pagination with filters.  Currently paging has some odd behavior when multiple filters are used while paging.
    * Additional testing and Cypress tests are needed for working with multiple filters and edge cases like the user adding or removing filters while viewing a filtered and paginated result set.
    * Sometimes the map is missing the polygons for a result set, not sure why it's probably a timing or side effect issue.
## Pending Features
    * The number one feature we wanted to add is the ability to preview PDFs associated with a process or a single document. The ability to preview should be limited to logged in users since the same is required for downloading the files.  Currently, the frontend is wired for displaying PDFs associated with a process and allowing them to also preview other documents tied to the process. 
    
    The frontend code for the feature is complete however one major change is still required on the Backend platform. Currently we have endpoints that expose files but for downloads only by registered users.  However for the preview we will need some sort of proxy that takes the process id and auth token and returns a link that can be showed in preview.
    Take a look at https://stackoverflow.com/questions/35480463/spring-display-pdf-file-in-browser-instead-of-downloading 
    2, The ability to save searches to an account. Would allow users to save a searches so they can reuse them in the future.
    3, Reporting Dashboard, features TBD.


## Importing Documents
Additional NEPA documents can be imported via the admin section.  Login as an admin and in the admin menu go to "Import New Documents".  The import has two steps, uploading files and extracting their content and uploading associated metadata.

***IMPORTANT***
Always create a backup of the production database before starting an import so it's possible to roll back a bad import.  Also, verify that upload works in a local / dev enviroment before uploading to the production database.

## Importing MetaData and PDFs
Instructions:

One .tsv/.csv at a time supported.

Header names must be exact.

Expected date format: yyyy-MM-dd or MM-dd-yyyy

"EIS Identifier" must represent a foldername that will be uploaded with files in it. The file system expects subfolders. The "Document" field must be exactly the same as the subfolder name.

Example: If you are going to upload NSF/NSF_00001/Final/file.pdf, then the corresponding CSV line must say Final under the Document header, and NSF_00001 for the EIS Identifier. When uploading, use bulk file import and drag the entire NSF/ base folder in. Otherwise, there will be incorrect search results and wrong/unavailable files listed for download.

The system detects matches by title, register date and document type. All non-blank, valid fields will overwrite existing fields. Existing metadata will be updated if it's a match except for the filename/folder values when there are files on disk.

If you're sure you want to overwrite existing folder or filenames, then use the Force Update header and put Yes for that row.

Valid, non-duplicate data will become new metadata records.

Update by internal ID works exactly the same, except it matches only by ID, and it does not add new records.

Required headers: Document, Federal Register Date, Title

Optional headers: Agency, State, Link, Notes, Comments Filename, EPA Comment Letter Date, Cooperating Agency, Summary, County, Subtype, Status, EIS identifier, Filename, Process ID, Force Update


### Troubleshooting
1, Imported metadata is visible but files are missing.

2, Metadata is not appearing in search results.


## Known bugs
* Issue with pagination with filters. Currently, pagination causes the filter(s) to be lost, the useEffect calls will need to be debugged to see why it's not firing correctly.
* Responsive design needs a full cleanup pass on how things grow and collapse on different view sizes.

## Pending Features
    * The number one feature we wanted to add is the ability to preview PDFs associated with a process or a single document. The ability to preview should be limited to logged-in users since the same is required for downloading the files.  Currently, the frontend is wired for displaying PDFs associated with a process and allowing them to also preview other documents tied to the process.
* Responsive breakpoints need to be worked over since a lot has changed after the creation of the layout structure.
    
The frontend code for the feature is complete however one major change is still required on the Backend platform. Currently, we have endpoints that expose files but for downloads only by registered users.  However, for the preview, we will need some sort of proxy that takes the process ID and auth token and returns a link that can be shown via a temporary link, that cannot be reused.
    Take a look at https://stackoverflow.com/questions/35480463/spring-display-pdf-file-in-browser-instead-of-downloading


