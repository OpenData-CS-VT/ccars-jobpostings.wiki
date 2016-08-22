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

* Mapped job postings from all three sources to the [job-posting schema](http://opendata.cs.vt.edu/dataset/jobs-schema/resource/c5b0612e-bfe5-4326-9ff2-53ad31969593) standard

* Enriched job postings with average wage data from the [Georgetown University’s Center for Education and the Workforce](https://cew.georgetown.edu/) and job title normalization assistance from [Glassdoor](https://www.glassdoor.com/index.htm)

* De-duplicated the data using an algorithm to identify identical job postings 

__Version 2.1__ `latest`

* Mine information for following missing fields from the [`jobDescription`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#23-jobdescription) of the posting:
 [`skills`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#16-skills), [`qualifications`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#14-qualifications), [`responsibilities`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#11-responsibilities), [`employmentType`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#10-employmenttype), [`educationRequirements`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#17-educationrequirements), [`experienceRequirements`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#15-experiencerequirements), [`jobBenefits`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#18-jobbenefits), [`incentiveCompensation`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#12-incentivecompensation), [`specialCommitments`](https://github.com/OpenData-CS-VT/ccars-jobpostings/wiki/Job-Posting-Schema#schema-specialcommitments).

* Geolocate the job postings 



