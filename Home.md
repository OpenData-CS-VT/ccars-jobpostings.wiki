CCARS Job Posting Datasets Wiki
=================

 * [Data Sources](#data-sources)
 * [Job Posting Schema](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema)
 * [Data Enrichments](#data-enrichments)
      * [Version 1.0](#Version-10)
      * [Version 2.1 <code>latest</code>](#version-21)
 * [How to access data?](#data-access)
      * [Data files & Formats](#data-packages--formats)
      * [Filestore API](#filestore-api)
           - query dataset groups, tags and other meta data.
      * [Datastore API](#datastore-api)
           - _search_ and _filter_ the data without having to download and upload the entire data file.
           - `Important Note:` Please refrain from issuing too many API requests too fast!
 * [Useful links](#useful-links)
      

## `Data Sources`
Currently, the __Open Data Open Jobs__ data set combines data from three sources: 

   * A daily feed of jobs from the __[National Labor Exchange](http://us.jobs/)__ made available by the [DirectEmployers Association, Inc.](http://www.directemployers.org/)
   * A snapshot of jobs in the __[Virginia Workforce Connection](https://www.vawc.virginia.gov/vosnet/Default.aspx)__ from mid-February 2016 made available by the [Virginia Employment Commission](http://www.vec.virginia.gov/)
   * A feed of schema tagged jobs available through an open API built by __[Devis](http://www.devis.com/)__ for the [Veterans Job Bank](http://www.veteranjobsbank.com/)

## `Enrichments`

After we ingest the job postings from the above mentioned sources we do following enrichments on them:

### __Version 1.0__

* Mapped job postings from all three sources to the [job-posting schema](http://opendata.cs.vt.edu/dataset/jobs-schema/resource/c5b0612e-bfe5-4326-9ff2-53ad31969593) standard

* Enriched job postings with average wage data from the [Georgetown University’s Center for Education and the Workforce](https://cew.georgetown.edu/) and job title normalization assistance from [Glassdoor](https://www.glassdoor.com/index.htm)

* De-duplicated the data using an algorithm to identify identical job postings 

### __Version 2.1__

* Mine information for following missing fields from the [`jobDescription`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#23-jobdescription) of the posting:
 [`skills`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#16-skills), [`qualifications`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#14-qualifications), [`responsibilities`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#11-responsibilities), [`employmentType`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#10-employmenttype), [`educationRequirements`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#17-educationrequirements), [`experienceRequirements`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#15-experiencerequirements), [`jobBenefits`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#18-jobbenefits), [`incentiveCompensation`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#12-incentivecompensation), [`specialCommitments`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#13-specialcommitments).

* Geolocate the job postings 

## Data Access
All CCARS job posting datasets are hosted on the <http://opendata.cs.vt.edu/>. Each dataset file or __resource file__ is available for download in both `JSON` & `Tab-separated` formats.

### Data Packages & Formats
We have published the data into following packages:

* [2010 - 2015 Job Postings](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2010-2015): We call these the historical dataset. There are around 1.4 million job postings in this dataset. On our portal we have published them in two formats (JSON & Tab-separated) and __due to its size they are further broken down into 4 parts__.
    - Part 1 ([`JSON`](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2010-2015/resource/d40efa75-ed86-4a01-9854-90d27539d477) | [`TSV`](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2010-2015/resource/76206ff0-0f3a-488c-b1f6-f6fa4a9e883b))
    - Part 2 ([`JSON`](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2010-2015/resource/c7d4d3e6-61fb-4985-920d-7ac20732083d) | [`TSV`](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2010-2015/resource/73da3adb-9d8f-493f-9d54-051309a8eecd))
   - Part 3 ([`JSON`](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2010-2015/resource/638255b0-cd2f-4b34-8abb-cf46f075bdfd) | [`TSV`](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2010-2015/resource/4487162d-8ae1-4a1f-99c3-075513676a5b))
   - Part 4 ([`JSON`](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2010-2015/resource/7e14bb60-2474-420b-ae7b-62b195051f1f) | [`TSV`](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2010-2015/resource/4c6a3eda-654a-44da-8214-330a828497d5))

* [2016 Job Postings](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2016) ([`JSON`](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2016/resource/62da570a-6970-46de-b206-dab067ba51eb) | [`TSV`](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2016/resource/295ab40a-92aa-421b-a62a-d712d1dc0c60)): This is a real-time feed that we're currently, updating regularly and so far is up to more than 300K job postings (mostly for Virginia, US) till date.

### Filestore API

We use [CKAN](https://www.ckan.org) to host these datasets. It allows us to store the datasets as flat files (using the filestore) and also provides a tools serve the data through a web API (using the datastore).

* Show all dataset packages: http://opendata.cs.vt.edu/api/3/action/package_list
  ```json

   {
     help: "http://opendata.cs.vt.edu/api/3/action/help_show?name=package_list",
     success: true,
     result: ["ccars-job-postings-2010-2015",
              "ccars-job-postings-2016",
              "jobs-schema"]
   }

   ```
* Show all dataset groups: http://opendata.cs.vt.edu/api/3/action/package_list

  ```json

   {
     help: "http://opendata.cs.vt.edu/api/3/action/help_show?name=group_list",
     success: true,
     result: ["job-postings"]
   }

   ```

* Show all information for a particular dataset package: http://opendata.cs.vt.edu/api/3/action/package_show?id=ccars-job-postings-2010-2015

   ```json
       {
         help: "http://opendata.cs.vt.edu/api/3/action/help_show?name=package_show",
         success: true,
         result: {
           license_title: "Creative Commons Non-Commercial (Any)",
           maintainer: "Rupinder Paul Khandpur",
           relationships_as_object: [ ],
           private: false,
           maintainer_email: "rupen@cs.vt.edu",
           num_tags: 1,
           id: "2002e48d-363e-40d1-9d1b-a134301126a7",
           metadata_created: "2016-05-18T18:45:10.225489",
           metadata_modified: "2016-08-22T19:18:53.248561",
           author: "CCARS",
           author_email: "rupen@cs.vt.edu",
           state: "active",
           version: "2.1",
           creator_user_id: "4bb99d27-54b6-4801-8a14-9cf89df01b34",
           type: "dataset",
           resources: [...],
           num_resources: 8,
           tags: [...],
           groups: [...],
           license_id: "cc-nc",
           relationships_as_subject: [ ],
           organization: {...},
           name: "ccars-job-postings-2010-2015",
           isopen: false,
           url: "",
           notes: "CCARS Job postings dataset. Each job posting has either the date posted or expires data in the period 2010 -- 2015.",
           owner_org: "4d45607e-1cc0-482c-a130-2511cfedbd3b",
           extras: [ ],
           license_url: "http://creativecommons.org/licenses/by-nc/2.0/",
           title: "CCARS Job Postings 2010 - 2015",
           revision_id: "4c938d18-aa42-48c4-be24-111c0f123d56"
         }
     }
   ```

* Show all recent changes to package list: http://opendata.cs.vt.edu/api/3/action/recently_changed_packages_activity_list

* Show last modified dates for resource files:
   - http://opendata.cs.vt.edu/api/3/action/package_search?q=2016
   - http://opendata.cs.vt.edu/api/3/action/package_search?q=2015

### Datastore API

In comparison to the fileStore which provides `blob` storage of whole files with no way to access or query parts of that file, the `DataStore` (provided by CKAN framework) is like a database in which individual data elements are accessible and queryable. 

#### Search API: 

<http://opendata.cs.vt.edu/api/3/action/datastore_search?resource_id=295ab40a-92aa-421b-a62a-d712d1dc0c60>

__`NOTE:`__ Through datastore API we've made available only the [2016 Job Postings](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2016) dataset and to access records in the dataset you __MUST USE__ this resource id: __`295ab40a-92aa-421b-a62a-d712d1dc0c60`__ that points to the 2016 job postings.

The datastore_search action allows you to search data in a resource. 

__Parameters__:	
   - __`resource_id`__ (`string`): id or alias of the resource to be searched against. *`REQUIRED`*
   - __`filters`__ (`dictionary`): matching conditions to select, e.g <code>{"fieldname1": "a", "fieldname2": "b"}</code>. `OPTIONAL`
   - __`q`__ (`string` or `dictionary`): full text query. If it’s a string, it’ll search on all fields on each row. If it’s a dictionary as <code>{"title": "magician", "datePosted": "2016-03-20"}</code>, it’ll search on each specific field. `OPTIONAL`
   - __`distinct`__ (`bool`): return only distinct rows. `OPTIONAL` | `DEFAULT: True`
   - __`plain`__ (`bool`): treat as plain text query. `OPTIONAL` | `DEFAULT: True` 
   - __`language`__ (`string`): language of the full text query. `OPTIONAL` | `DEFAULT: english`
   - __`limit`__ (`int`): maximum number of rows to return. `OPTIONAL` | `DEFAULT: 100`
   - __`offset`__ (`int`): offset this number of rows. `OPTIONAL`
   - __`fields`__ (`list` or `comma separated string`) fields to return. `OPTIONAL` | `Default: all fields in original order`
   - __`sort`__ (`string`): comma separated field names with ordering e.g.: <code>"fieldname1, fieldname2"</code>. `OPTIONAL`

__`Examples:`__

* To query job postings that contain keyword _"cyber"_: <http://opendata.cs.vt.edu/api/3/action/datastore_search?resource_id=295ab40a-92aa-421b-a62a-d712d1dc0c60&q=%22cyber%22>

* To query job postings with an organization name _"PwC"_: <http://opendata.cs.vt.edu/api/3/action/datastore_search?resource_id=295ab40a-92aa-421b-a62a-d712d1dc0c60&q={%22hiringOrganization%22:%22pwc%22}>

* To query specific fields only:<http://opendata.cs.vt.edu/api/3/action/datastore_search?resource_id=295ab40a-92aa-421b-a62a-d712d1dc0c60&q={%22hiringOrganization%22:%22pwc%22,%22title%22:%22associate%22}&fields=title,hiringOrganization,jobLocation&limit=10>

`Important Notes`: 
- In case of _"cyber"_ we did a full-text query whereas to search for postings by organization "PricewaterhouseCoopers" (PwC) we ran a field specific query, in both cases it is run as a `case-insensitive` query search.
- Since we have nested JSON structures, `filters` might not work as expected through the `action API` instead we suggest a workaround where you could build your query __`q`__ with multiple fields (as shown in _"PwC"_ example) and then filter the result from within in your application.

__`Using Pagination:`__ The output json also returns the total number of records that matched the query alongwith links for the next page to iterate over all records.

 <http://opendata.cs.vt.edu/api/3/action/datastore_search?resource_id=295ab40a-92aa-421b-a62a-d712d1dc0c60&q=%7B%22title%22:%20%22mechanic%22%7D&limit=10&fields=title,normalizedTitle,hiringOrganization>

```json
 {
    help: "http://opendata.cs.vt.edu/api/3/action/help_show?name=datastore_search",
    success: true,
    result: {
       resource_id: "295ab40a-92aa-421b-a62a-d712d1dc0c60",
       fields: [...],
       q: {
         title: "mechanic"
        },
       records: [ {...}, {...}, {...}, {...}, {...},
                  {...}, {...}, {...}, {...}, {...}},
       limit: 10,
       _links: {
            start: "/api/3/action/datastore_search?q=%7B%22title%22%3A+%22mechanic%22%7D&limit=10&resource_id=295ab40a-92aa-421b-a62a-d712d1dc0c60",
            next: "/api/3/action/datastore_search?q=%7B%22title%22%3A+%22mechanic%22%7D&offset=10&limit=10&resource_id=295ab40a-92aa-421b-a62a-d712d1dc0c60"
        },
        total: 2655,
     }
  }

```


## Useful Links:

 * To post or track issues, milestone announcement and provide other feedback related to the CCARS dataset please use [link](https://github.com/OpenData-CS-VT/ccars-jobpostings/issues).
 * [CCARS Job Posting Dataset (Development) Project Website](https://opendata-cs-vt.github.io/ccars-jobpostings/)
 * Checkout our CS@VT's [open-data portal](http://opendata.cs.vt.edu/)
 * For more information regarding Datastore API please to refer to [CKAN's documentation](http://docs.ckan.org/en/latest/maintaining/datastore.html#ckanext.datastore.logic.action.datastore_search) webpage.


