# Creating a GeoNames Database

Here is my process for creating a GeoNames database. This is an adaptation from [Coleman McCormick](https://github.com/colemanm/gazetteer/blob/master/docs/geonames_postgis_import.md).

## Downloading the data

GeoNames data comes in tab-delimited, UTF8 encoded text files. The schema and relations can be found on the Gazetteer and Postal Codes portions of the website (see sources for links).

    mkdir ~/geonames && mkdir ~/geonames/postalcodes
    cd ~/geonames
    wget http://download.geonames.org/export/dump/allCountries.zip
    wget http://download.geonames.org/export/dump/alternateNames.zip
    wget http://download.geonames.org/export/dump/countryInfo.txt
    wget http://download.geonames.org/export/dump/iso-languagecodes.txt
    wget http://download.geonames.org/export/dump/featureCodes_en.txt
    wget http://download.geonames.org/export/dump/timeZones.txt
    wget http://download.geonames.org/export/dump/admin2Codes.txt
    cd ~/geonames/postalcodes
    wget http://download.geonames.org/export/zip/allCountries.zip

    unzip ~/geonames/allCountries.zip
    unzip ~/geonames/alternateNames.zip
    unzip ~/geonames/postalcodes/allCountries.zip

## Setup the Database

We first have to create the database, procedural language, and setup PostGIS (for this example, we're using version 2.2):

    createdb -d geonames -U postgres
    createlang -U postgres plpgsql geonames
    psql -U postgres -d geonames -f /usr/share/postgresql/9.5/contrib/postgis-2.2/postgis.sql
    psql -U postgres -d geonames -f /usr/share/postgresql/9.5/contrib/postgis-2.2/spatial_ref_sys.sql
    psql -U postgres -d geonames -f /usr/share/postgresql/9.5/contrib/postgis-2.2/postgis_comments.sql

Then we create the tables for each of the text files:

    create table geoname (
        geonameid   INT,
        name VARCHAR(200),
        asciiname VARCHAR(200),
        alternatenames TEXT,
        latitude FLOAT,
        longitude FLOAT,
        fclass CHAR(1),
        fcode VARCHAR(10),
        country VARCHAR(2),
        cc2 VARCHAR(60),
        admin1 VARCHAR(20),
        admin2 VARCHAR(80),
        admin3 VARCHAR(20),
        admin4 VARCHAR(20),
        population BIGINT,
        elevation INT,
        gtopo30 INT,
        timezone VARCHAR(40),
        moddate DATE
     );

    create table alternatename (
        alternatenameId INT,
        geonameid INT,
        isoLanguage VARCHAR(7),
        alternateName VARCHAR(200),
        isPreferredName BOOLEAN,
        isShortName BOOLEAN,
        isColloquial BOOLEAN,
        isHistoric BOOLEAN
     );

    create table "countryinfo" (
        iso_alpha2 CHAR(2),
        iso_alpha3 CHAR(3),
        iso_numeric INT,
        fips_code VARCHAR(3),
        name VARCHAR(200),
        capital VARCHAR(200),
        areainsqkm DOUBLE PRECISION,
        population INT,
        continent VARCHAR(2),
        tld VARCHAR(10),
        currencycode VARCHAR(3),
        currencyname VARCHAR(20),
        phone VARCHAR(20),
        postalcode VARCHAR(100),
        postalcoderegex VARCHAR(200),
        languages VARCHAR(200),
        geonameId INT,
        neighbors VARCHAR(50),
        equivfipscode VARCHAR(3)
     );

    CREATE TABLE iso_languagecodes(
        iso_639_3 CHAR(4),
        iso_639_2 VARCHAR(50),
        iso_639_1 VARCHAR(50),
        language_name VARCHAR(200)
     );

    CREATE TABLE admin2CodesAscii (
        code CHAR(80),
        name TEXT,
        nameAscii TEXT,
        geonameid INT
     );

    CREATE TABLE featureCodes (
        code CHAR(7),
        name VARCHAR(200),
        description TEXT
     );

    CREATE TABLE timeZones (
        timeZoneId VARCHAR(200),
        GMT_offset NUMERIC(3,1),
        DST_offset NUMERIC(3,1),
        raw_offset NUMERIC(3,1)
     );

    CREATE TABLE postalcodes (
        countrycode CHAR(2),
        postalcode  VARCHAR(20),
        placename   VARCHAR(180),
        admin1name  VARCHAR(100),
        admin1code  VARCHAR(20),
        admin2name  VARCHAR(100),
        admin2code  VARCHAR(20),
        admin3name  VARCHAR(100),
        admin3code  VARCHAR(20),
        latitude    FLOAT,
        longitude   FLOAT,
        accuracy    SMALLINT
     );

Then we copy the data into its respective table:

    copy geoname (geonameid,name,asciiname,alternatenames,latitude,longitude,fclass,fcode,country,cc2,admin1,admin2,admin3,admin4,population,elevation,gtopo30,timezone,moddate) from '/absolutePath/allCountries.txt' null as '';
    copy alternatename  (alternatenameid,geonameid,isolanguage,alternatename,ispreferredname,isshortname,iscolloquial,ishistoric) from '/absolutePath/alternateNames.txt' null as '';
    copy countryinfo (iso_alpha2,iso_alpha3,iso_numeric,fips_code,name,capital,areainsqkm,population,continent,tld,currencycode,currencyname,phone,postalcode,postalcoderegex,languages,geonameid,neighbors,equivfipscode) from '/absolutePath/countryInfo.txt' null as '';
    
Then we need to indicate which fields are primary keys and delineate foreign key constraints:

    


## Known Issues

* When attempting to run the SQL copy commands, sometimes it will throw an error stating you don't have permission to access the file.
    * Try to use the absolute path from root to the file
    * Try to change the permissions of the folder (in linux its chmod [rwx per user] file or folder)
    * Try to use system user or a created user in PostgreSQL with read/write access to the database instead of postgres user
* Tags are stored in hstore for quick indexing per unique object per table.
    * Make sure you setup your styles before hand as this is what the tables use for the schema.
    * Otherwise, you will have to parse out the tags data for the desired fields.

## Sources (Many Thanks!)

* Coleman McCormicks gazetteer - https://github.com/colemanm/gazetteer/blob/master/docs/geonames_postgis_import.md
* GeoNames Gazetteer data - http://download.geonames.org/export/dump/
* GeoNames Postal Code data - http://download.geonames.org/export/zip/