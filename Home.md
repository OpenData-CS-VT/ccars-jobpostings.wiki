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

* [OpenJobs Job Postings](http://opendata.cs.vt.edu/dataset/openjobs-jobpostings): Monthly snapshots of job postings.

### Filestore API

We use [CKAN](https://www.ckan.org) to host these datasets. It allows us to store the datasets as flat files (using the filestore) and also provides a tools serve the data through a web API (using the datastore).

* Show all dataset packages: http://opendata.cs.vt.edu/api/3/action/package_list
  ```json

   {
     help: "http://opendata.cs.vt.edu/api/3/action/help_show?name=package_list",
     success: true,
     result: ["openjobs-jobpostings",
              "openjobs-jobposting-schema"]
   }

   ```

* Show all information for a particular dataset package: http://opendata.cs.vt.edu/api/3/action/package_show?id=openjobs-jobpostings
   ```json
       {
         help: "http://opendata.cs.vt.edu/api/3/action/help_show?name=package_show",
         success: true,
         result: {
           license_title: "Creative Commons Attribution Share-Alike",
           maintainer: "Rupinder Paul Khandpur",
           relationships_as_object: [ ],
           private: false,
           maintainer_email: "rupen@cs.vt.edu",
           num_tags: 1,
           id: "ab0abac3-2293-4c9d-8d80-22d450254389",
           metadata_created: "2017-08-08T18:56:15.397747",
           metadata_modified: "2017-08-09T21:50:18.025766",
           author: "Rupinder Paul Khandpur",
           author_email: "rupen@cs.vt.edu",
           state: "active",
           version: "2.1",
           creator_user_id: "3cf76802-42d9-42b2-831e-f5b5d9cafed5",
           type: "dataset",
           resources: [...],
           num_resources: 19,
           tags: [...],
           groups: [ ],
           license_id: "cc-by-sa",
           relationships_as_subject: [ ],
           organization: {},
           name: "openjobs-jobpostings",
           isopen: true,
           url: "",
           notes: "Monthly snapshots of job postings.",
           owner_org: "348de04f-d402-4c4a-a473-ef56e6dd4cdc",
           extras: [ ],
           license_url: "http://www.opendefinition.org/licenses/cc-by-sa",
           title: "OpenJobs JobPostings",
           revision_id: "d3443437-45a2-4171-ba5a-61f64d837910"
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


