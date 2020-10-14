* `/help-with-activity`


```
{
  nameSurname: string;
  birthDate: string;
  faculty: UKFaculty;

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

`Faculty`:
```
{
    attributeId: number,
    id: number,
    value: string
}
```

`Skill`:
```
{
    id: number,
    name: string
}
```

e.g.:
```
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
}
```