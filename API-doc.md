This doc should contain all the information regarding APIs that we expose to the frontend for calling us and getting the data.

Currently, we expose 6 API endpoints:
* `/faculties`
* `/activities`
* `/skills`
* `/want-to-help` 
* `/need-help`
* `/payment`

We'll specify what each of them should return and what errors can arise when wrong data is sent to the endpoint.

### `/faculties`
This endpoint returns list of faculties in our database. Each faculty returned will be of type
```python
{
    "attribute_id": int,
    "id": int,
    "value": str
}
```
The example response thus should look like follows:
```c
[
    {
        "attribute_id": 1,
        "id": 1,
        "value": "Lekárska fakulta (LF UK)"
    },
    {
        "attribute_id": 1,
        "id": 2,
        "value": "Právnická fakulta (PraF UK)"
    },
    // ... and more faculties
]
```
No error should be thrown when calling this endpoint.

### `/activities`
This endpoint returns list of activities in our database. Each faculty returned will be of type
```python
{
    "description": str?,
    "id": int,
    "name": str
}
```
Where `str?` represents a string that can be `null`, so check for `null` value before usage.

The returned list will look like the following:
```c
[
    {
        "description": null,
        "id": 1,
        "name": "Online vzdelávanie detí"
    },
    {
        "description": "Nejaký pekný text o šití rúšok",
        "id": 2,
        "name": "Šitie rúšok"
    },
    // ... and more activities
]
```
No error should be thrown when calling this endpoint.

### `/skills`
This endpoint returns list of skills in our database that have been approved by coordinators - the approved skills are marked with both `visible` and `validated` fields in the database marked as `True`. Each skill returned will be of type
```python
{
    "id": int,
    "name": str
}
```
The json returned will look like the following:
```c
[
    {
        "id": 1,
        "name": "Pedagogické vzdelanie alebo pedagogické minimum"
    },
    {
        "id": 2,
        "name": "Prebiehajúce lekárske vzdelanie"
    },
    // ... and more skills
]
```
No error should be thrown when calling this endpoint.

### `/help-with-activity`
This endpoint should be called whenever the user fills out the `help-with-activity` form. Request sent to backend will have the following structure:
```python
{
  nameSurname: string;
  birthDate: string;
  faculty: Faculty;

  permanentStreetAddress: string;
  permanentZipCode: string;
  permanentCity: string;
  permanentCountry: string;

  activityCity: string;
  activityCountry: string;

  skills: Skill[];
  readyToHelpStartDate: string;
  readyToHelpEndDate: string;

  phoneNumber: string;
  email: string;

  hasProtectiveItems: boolean;
}
```
where both `Faculty` and `Skill` types are specified above in [/faculties](#faculties) and [/skills](#skills) endpoints.

Example of sent request (with filled data) could look like following:
```python
{
  nameSurname: "Jane Doe";
  birthDate: "1986-09-01";
  faculty: {
    attributeId: 1,
    id: 1,
    value: "Lekárska fakulta (LF UK)"
  };

  permanentStreetAddress: "Hlavná 14";
  permanentZipCode: "81001";
  permanentCity: "Bratislava";
  permanentCountry: "Slovensko";

  activityCity: "Námestovo";
  activityCountry: "Slovensko";

  skills: [
    {
        id: 1,
        name: "Pedagogické vzdelanie alebo pedagogické minimum"
    },
    {
        id: 2,
        name: "Prebiehajúce lekárske vzdelanie"
    },
  ];
  readyToHelpStartDate: "2020-11-01";
  readyToHelpEndDate: "2021-10-31";

  phoneNumber: "+421 987 654 321";
  email: "doe15@uniba.sk";

  hasProtectiveItems: "true";
}
```
Response when all the data are correct (we check for validity also in the backend), we send back the following response:
```python
TODO: Add `/help-with-activity` endpoint response description after the backend logic is implemented
```
If the data from the frontend are not alright, backend will send back one of these responses:
```python
TODO Add error resposnes
```

### `/need-help`
```python
TODO: Add `/need-help` endpoint description after it's implemented
```

### `/help-with-`
```python
TODO: Add `/payment` endpoint description after it's implemented
```