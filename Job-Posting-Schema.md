### What schema we use:

The schema for CCARS job posting datasets is adapted from [Job Posting schema](http://schema.org/JobPosting). In future, as the ETL pipeline for these datasets mature we might try to fully adhere to the [Job Posting schema](http://schema.org/JobPosting) but for now, we have appended few fields that accomodates the data variety from different sources.

To access and download the schema use this [link](http://opendata.cs.vt.edu/dataset/jobs-schema/resource/c5b0612e-bfe5-4326-9ff2-53ad31969593)

### Fields in our schema

1. <a href="#schema-positionPeriod" name="schema-positionPeriod" class="anchor">positionPeriod</a> `json-object` : Any start or end date of employment associated with this job.
    -  [`positionPeriod.startDate`](#schema-positionPeriod-startDate) `string` 
    -  [`positionPeriod.endDate`](#schema-positionPeriod-endDate) `string`

2. [`datePosted`](#schema-datePosted) `string`: A date value string in ISO 8601 date format, on which job was posted.

3. [`dateExpires`](#schema-datePosted) `string`: A date value string in ISO 8601 date format, on which job posting will expire.

4. [`hiringOrganization`](#schema-hiringOrganization) `json-object`: An organization such as a school, NGO, corporation, club, etc. offering the job position.
     - [`hiringOrganization.location`](#schema-hiringOrganization.location) `string`: A free-text string specifying location of the hiring organization.
     - [`hiringOrganization.organizationCode`](#schema-hiringOrganization.organizationCode) `string`: This can be either 2 or 6 digit value string specifying the NAICS code for the hiring organization.
     - [`hiringOrganization.organizationDescription`](#schema-hiringOrganization.organizationDescription) `string`: A free-text description string of the organization.
     - [`hiringOrganization.organizationTaxID`](#schema-hiringOrganization.organizationTaxID) `string`: The Tax / Fiscal ID of the organization or person, e.g. the TIN in the US or the CIF/NIF in Spain.
     - [`hiringOrganization.url`](#schema-hiringOrganization.organizationDescription) `string`: The website url for the hiring organization.
     - [`hiringOrganization.geo`](#schema-hiringOrganization.geo) `json-object`: A geographical coordinate for hiring organization's location.
     -  [`hiringOrganization.geo.latitude`](#schema-hiringOrganization.geo.latitude) `number`
     -  [`hiringOrganization.geo.longitude`](#schema-hiringOrganization.geo.longitude) `number`
     - [`hiringOrganization.organizationName`](#schema-hiringOrganization.organizationName) `string`: The name of the hiring organization.
     - [`hiringOrganization.organizationUnit`](#schema-hiringOrganization.organizationUnit) `string`: The name of unit within the hiring organization to which this job posting belongs to.
     - [`hiringOrganization.addtionalName`](#schema-hiringOrganization.organizationUnit) `json-object`: Any additional names by which the hiring organization is known by.
     - [`hiringOrganization.contact`](#schema-hiringOrganization.contact) `json-object`: contact information for the organization or person for this job posting (for all sub-fields please refer [Card schema](http://json-schema.org/card)

5. [`id`](#schema-id) `string` `required`: The unique identifier for a job posting.

6. [`salaryCurrency`](#schema-salaryCurrency) `string`: The currency (in 3-letter ISO 4217 format) of the salary.

7. [`title`](#schema-title) `string` `required`: A free-text string value specifying the job title.

8. [`normalizedTitle`](#schema-normalizedTitle) `json-object`: Normalize the `title` to [ONET](https://www.onetonline.org/) encoding.
    - [`normalizedTitle.onetName`](#schema-normalizedTitle-onetName) `string`: ONET job title name.
    - [`normalizedTitle.onetName`](#schema-normalizedTitle-onetCode) `string`: ONET job title code.

9. [`occupationalCategory`](#schema-occupationalCategory) `array-of-strings`: categories describing the job. Use [BLS O*NET-SOC taxonomy](http://www.onetcenter.org/taxonomy.html). Includes list of applicable ONET encodings.

10. [`employmentType`](#schema-employmentType) `array-of-strings`: Type of employment (e.g. full-time, part-time, contract, temporary, seasonal, internship).

11. [`responsibilities`](#schema-employmentType) `array-of-strings`: Responsibilities associated with this role.

12. [`incentiveCompensation`](#schema-incentiveCompensation) `array-of-strings`: Description of bonus and commission compensation aspects of the job.

13. <a href="#schema-specialCommitments" name="schema-specialCommitments" class="anchor">specialCommitments</a> `array-of-strings`: Any special commitments associated with this job posting. Valid entries include VeteranCommit, MilitarySpouseCommit, etc.

14. [`qualifications`](#schema-qualifications) `array-of-strings`: Specific qualifications required for this role.

15. [`experienceRequirements`](#schema-experienceRequirements) `array-of-strings`: Description of experience requirements for the position..

16. [`skills`](#schema-skills) `array-of-strings`: Description of skills needed for the position..

17. [`educationRequirements`](#schema-educationRequirements) `array-of-strings`: Description of education requirements for the position. 

18. [`jobBenefits`](#schema-jobBenefits) `array-of-strings`: Description of benefits associated with the job.

19. [`numberOfOpenings`](#schema-numberOfOpenings) `string` `default:1`: Number of available positions for this employment type, .

20. [`baseSalary`](#schema-baseSalary) `json-object`
   - [`baseSalary.salary`](#schema-salary) `number` `default:0`: The base salary of the job or of an employee for the specified role.
   - [`baseSalary.maxSalary`](#schema-maxSalary) `number` `default:0`: The maximum base salary of the job or of an employee for the specified role if the base salary is a range.
   - [`baseSalary.minSalary`](#schema-minSalary) `number` `default:0`: The minimum base salary of the job or of an employee for the specified role if the base salary is a range.
   - [`baseSalary.medianSalary`](#schema-medianSalary) `number` `default:0`: The median salary for this job role type.
    
21. [`workHours`](#schema-workHours) `string`: The typical working hours for this job (e.g. 1st shift, night shift, 8am-5pm).

22. [`url`](#schema-url) `string`: The url of the job posting.

23. [`jobDescription`](#schema-jobDescription) `string`: A free-text description for this job.

24. [`jobLocation`](#schema-jobLocation) `json-object`: The geographic location associated with the job position.
     - [`jobLocation.address`](#schema-jobLocation.address) `json-object`: The specified address for the job opening. Please refer to [Address schema](http://json-schema.org/address") for all sub-fields.
     - [`jobLocation.geo`](#schema-jobLocation.geo) `json-object`: A geographical coordinate for the job opening location.
     -  [`jobLocation.geo.latitude`](#schema-jobLocation.geo.latitude) `number`
     -  [`jobLocation.geo.longitude`](#schema-jobLocation.geo.longitude) `number`
