
## :large_blue_circle: 1. API: GetCountryList
### Explanation
To get a list of countries.
### URL: /api/v1/countries
### METHOD: GET

#### Response
##### Header
```json
{
    "Content-Type": "application/json"
}
```

##### Body
```json
// write a comment
{
    "countries" : [
        {"country_code" :"CH",
		"country_name":"Switzerland"}
		{"country_code":"JP",
		"country_name":"Japan"}
		{"country_code":"PL",
		"country_name":"Poland"}
    ]
}
```

| **Name** | **Type** | **Description** |
|---------|----------|--------|
| country_name | string | Name of Country |
| country_code | string | Code of Country |


## :large_blue_circle: 2.  API: PostDate
### Explanation
To post start date, end date and number of date into API.

### URL: /api/v1/insurance
### METHOD: POST

#### Request
##### Header
```json
{
    "Content-Type": "application/json"
}
```

##### Body
```json
// Success (status code: 200)
{
	"date_id" : "21/08/2020",
	"number_date" : 6,
	"package_id" : "CH"
}
```
| **Name** | **Type** | **Description** |
|---------|----------|--------|
| date_id | string | Date ID |
| number_date | int | Amount of Trip Day |
| package_id | int | ID of Package |

##  :large_blue_circle: 3. API : GetPackageList
### Explanation
To get a list of packages.	

### URL : /api/v1/countries?id=2		
### METHOD: GET

#### Response
##### Header
```json
{
    "Content-Type": "application/json"
}
```
##### Body
```json
// 
{ [
	{"id" :  1,
	"package_name" :  "A"}
	]
}
```
| **Name** | **Type** | **Description** |
|---------|----------|--------|
| id | int | ID of package |
| package_name | String | Name of Package |

##  :large_blue_circle: 4. API : PostUserDetail
### Explanation
To post user details into API

### URL : /api/v1/userdetail
### METHOD: POST

#### Request
##### Header
```json
{
    "Content-Type": "application/json"
}
```
##### Body
```json
// 
{	
	"title": "Ms.",
	"firstname": "Tidanat",
	"lastname": "Kumpuak",
	"citizen_id": "1234567899999",
	"birth_date": 12/08/1997,
	"citizen_number": 1,
	"beneficially_name": "Yaya Kumpuak"
}
```
| **Name** | **Type** | **Description** |
|---------|----------|--------|
| title | string | Title of Name|
| firstname| decimal | Firstname of Travaller |
| lastname | int | Lastname of Travaller |
| citizen | string | Citizen ID |
| birth_date| string | Date of Birth |
| citizen_number| string | Amount of Traveller|
| beneficially_name | string | Name of Beneficiary |


##  :large_blue_circle: 5. API : GetInsurancePremium
### Explanation
To get a calculated insurance premium from ...

### URL : /api/v1/insurance/:package_id
### METHOD: GET

#### Request
##### Header
```json
{
    "Content-Type": "application/json"
}
```
##### Body
```json
// Success (status code: 200)
{
	insurance_number : "GTL-02291-02455-001",
	[
		"package_id" : 1,
		"package_details" : "xxxx",
		"price" : 357.00
	]
}
```

 
| **Name** | **Type** | **Description** |
|---------|----------|--------|
| package_id | int | ID of Package |
| package_details | string | Detail of Package |
| price | float | Price of Insurance Package |




##  :large_blue_circle: 6. API : GetUserDetail
### Explanation
To get user details...

### URL : /api/v1/payment/insurance_id				
### METHOD: POST

#### Response
##### Header
```json
{
    "Content-Type": "application/json"
}
```
##### Body
```json
// Success (status code: 200)
{
	"title": "Ms.",
	"firstname": "Tidanat",
	"lastname": "Kumpuak",
	"citizen": "1234567899999",
	"birth_date": 12/08/1997,
}
```

  

| **Name** | **Type** | **Description** |
|---------|----------|--------|
| title | string | Title of Name|
| firstname| string | Firstname of Travaller |
| lastname | string | Lastname of Travaller |
| citizen | int | Citizen ID |
| birth_date| string | Date of Birth |


##  :large_blue_circle: 7. API : PostConfirmPayment
### Explanation
To post a confirm payment by sending payment information to make a purchase from the bank.


### URL : /api/v1/payment/:insurance_id				
### METHOD: POST

#### Response
##### Header
```json
{
    "Content-Type": "application/json"
}
```
##### Body
```json
// Success (status code: 200)
{
	"transaction_id",
	"ref_id" : 447939,
}
```

| **Name** | **Type** | **Description** |
|---------|----------|--------|
| transaction_id | int | ID of Transaction |
| ref_id| int | ID of Reference |


## API : GetConfirmPayment
### Explanation
To get a confirm payment by sending payment information to make a purchase from the bank.

### URL : /api/v1/payment/:insurance_id			
### METHOD: GET

#### Response
##### Header
```json
{
    "Content-Type": "application/json"
}
```
##### Body
```json
// Success (status code: 200)
{
	"transaction_id",
}
```

| **Name** | **Type** | **Description** |
|---------|----------|--------|
| transaction_id | int | ID of Transaction |

