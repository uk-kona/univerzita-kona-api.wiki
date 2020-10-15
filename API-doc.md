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

### `/want-to-help`
```python
TODO: Add `/want-to-help` endpoint description after it's implemented
```

### `/need-help`
```python
TODO: Add `/need-help` endpoint description after it's implemented
```

### `/payment`
```python
TODO: Add `/payment` endpoint description after it's implemented
```