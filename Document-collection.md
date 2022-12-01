The integration of new documents into the platform requires a series of steps involving scraping the [Environmental Protection Agency database](https://cdxapps.epa.gov/cdx-enepa-II/public/action/eis/search), the automatic meta-data extraction and insertion into the NEPAccess database. The process is as follows:

 1. Scrape the EPA database: Run the [epa scrapper](https://github.com/NEPAccessProject/scrapeepa).
 2. Insert the documents in the database, generated the documents ids and extract the text.
 3. Meta-data extraction: 
    1. Run the [document alignment](https://github.com/NEPAccessProject/nepanlp/tree/main/document_alignment).
    2. Run the Action Category and Decision Type [classfiers](https://github.com/NEPAccessProject/nepanlp/tree/main/action_decision).
 4. Insert the meta-data into the database.
