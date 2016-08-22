### Currently, the __Open Data Open Jobs__ data set combines data from three sources: 

* A daily feed of jobs from the __[National Labor Exchange](http://us.jobs/)__ made available by the [DirectEmployers Association, Inc.](http://www.directemployers.org/)

* A snapshot of jobs in the __[Virginia Workforce Connection](https://www.vawc.virginia.gov/vosnet/Default.aspx)__ from mid-February 2016 made available by the [Virginia Employment Commission](http://www.vec.virginia.gov/)

* A feed of schema tagged jobs available through an open API built by __[Devis](http://www.devis.com/)__ for the [Veterans Job Bank](http://www.veteranjobsbank.com/)

### We have further grouped the published data into 2 groups:

* [2010 - 2015 Job Postings](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2010-2015): We call these the historical dataset. There are around 1.4 million job postings in this dataset. On our portal we have published them in two formats (JSON & Tab-separated) and due to its size they are further broken down in to 4 parts. 

* [2016 Job Postings](http://opendata.cs.vt.edu/dataset/ccars-job-postings-2016): This is a real-time feed that we're currently, updating regularly and so far is up to more than 300K job postings (mostly for Virginia, US) till date.

### Enrichments

After we ingest the job postings from the above mentioned sources we do following enrichments on them:

__Version 1.0__

* Mapped job postings from all three sources to the [job-posting schema](http://opendata.cs.vt.edu:8080/dataset/jobs-schema/resource/99d3b160-f21b-4a3d-9e37-f0a24fd6531b) standard

* Enriched job postings with average wage data from the [Georgetown University’s Center for Education and the Workforce](https://cew.georgetown.edu/) and job title normalization assistance from [Glassdoor](https://www.glassdoor.com/index.htm)

* De-duplicated the data using an algorithm to identify identical job postings 

__Version 2.1__ `latest`

* Mine information for following missing fields from the [`jobDescription`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#jobDescription) of the posting:
 [`skills`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#schema-skills), [`qualifications`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#schema-qualifications), [`responsibilities`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#schema-responsibilities), [`employmentType`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#schema-employmentType), [`educationRequirements`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#schema-educationRequirements), [`experienceRequirements`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#schema-experienceRequirements), [`jobBenefits`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#schema-jobBenefits), [`incentiveCompensation`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#schema-incentiveCompensation), [`specialCommitments`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#schema-specialCommitments).

* Geolocate the job postings 



