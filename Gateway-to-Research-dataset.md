# Gateway to Research dataset

[Gateway to Research](https://gtr.ukri.org/) (GtR) is the UKRI portal onto publicly funded research.

We're collecting an updated data snapshot every week.

## Accessing data

To load the data tables, first initialise the GtR data getter class

```python
from getters import gtr

# Initialise class to access the most recent data version
Gtr = gtr.GtrGetter()
```

The getters provide access to four data tables:
- [projects](#projects): Titles and abstracts of projects funded by the UKRI
- [funds](#funds): Data about the amount of funding for each project
- [organisations](#organisations): List of organisations linked to the projects
- [persons](#persons): List of people linked to the projects

In the following we provide simple schemas, ie column names and descriptions. Note that some columns contain no information (likely an API artefact) but their names are kept for the sake of completeness.

### Projects

```python
Gtr.projects
```

Information about 150,000+ projects funded by the UKRI (as of autumn 2024).

| Column                      | Description                                                                 |
|------------------------------|-----------------------------------------------------------------------------|
| `links`                      | Links to other GtR data tables|
| `ext`                        | n/a |
| `id`                         | Unique database entry id|
| `outcomeid`                  | n/a |
| `href`                       | API link|
| `created`                    | Timestamp indicating when the record was created|
| `updated`                    | n/a |
| `identifiers`                | Project reference numbers (can be more than one)|
| `title`                      | Title the project|
| `status`                     | Current status of the project: 'Active' or 'Closed'|
| `grantCategory`              | Type of grant, such as 'Research Grant', 'Studentship', 'Collaborative R&D' and others|
| `leadFunder`                 | Lead funding organisation, usually a research council or Innovate UK|
| `leadOrganisationDepartment` | Department in the funded organisation leading the project|
| `abstractText`               | Description of the project|
| `techAbstractText`           | Technical description of the project (if available)|
| `potentialImpact`            | Statement describing the potential impact of the project or research (if available)|
| `healthCategories`           |n/a  |
| `researchActivities`         |n/a  |
| `researchSubjects`           | Research categories|
| `researchTopics`             | Research categories (unclear what's the difference with `researchActivities`|
| `rcukProgrammes`             |n/a  |
| `start`                      |n/a  |
| `end`                        |n/a  |
| `participantValues`          | Organisations participating in the project (if available) |


### Funds

```python
Gtr.funds
```

Information about project funding


| Column                      | Description                                                                 |
|------------------------------|-----------------------------------------------------------------------------|
|`links`| Links to other GtR data tables|
|`ext`|n/a |
|`id`| Unique database entry id|
|`outcomeid`|n/a |
|`href`|API link|
|`created`| Timestamp indicating when the record was created|
|`updated`|n/a |
|`start`| Timestamp when the funding period started |
|`end`| Timestamp when the funding period ended |
|`valuePounds`| Amount of funding|
|`category`| Funding category, can be one of three values: INCOME_ACTUAL, EXPENDITURE_ACTUAL and SUPPLEMENTARY_UNIT_AWARDS. Most of the entires are INCOME_ACTUAL|
|`type`|n/a |

### Organisations

```python
Gtr.organisations
```

| Column                      | Description                                                                 |
|------------------------------|-----------------------------------------------------------------------------|
|`links`| Links to other GtR data tables such as projects or persons|
|`ext`|n/a |
|`id`| Unique database entry id|
|`outcomeid`|n/a |
|`href`|API link|
|`created`| Timestamp indicating when the record was created|
|`updated`|n/a |
|`name`| Name of the organisation |
|`regNumber`|n/a |
|`website`|n/a |
|`addresses`| Address of the organisation (if available)|

### Persons

```python
Gtr.persons
```

| Column                      | Description                                                                 |
|------------------------------|-----------------------------------------------------------------------------|
|`links`| Links to other GtR data tables such as projects and organisations|
|`ext`|n/a |
|`id`| Unique database entry id|
|`outcomeid`| n/a |
|`href`|API link|
|`created`| Timestamp indicating when the record was created|
|`updated`|n/a |
|`firstName`| First name |
|`otherNames`| Other names|
|`surname`| Last name|
|`email`|n/a |
|`orcidId`| ORCID if available|


