
# Database Name : AllianzInsurance

### Table name : country

| **Name** | **Type** | **Description** | **Example** |
| ----------|:------------ |:---------------- |:-----------:|
| country_code | int | Code of country | 2 |
| country_name | string | Name of country | Switzerland |
| url| string | URL | http://localhost:4200/|


  
 
### Table name : insurance_package

| **Name** | **Type** | **Description** | **Example** |
| ----------|:------------ |:---------------- |:-----------:|
| country_code | int | Code of country | 1 |
| package_list | object| A List of Package | xxxxxxx |
| package_name | string | Name of package | Package A |
| package_detail | object| Detail of package| xxxxxxxxx |

  
 

### Table name : insurance_premium

| **Name** | **Type** | **Description** | **Example** |
| ----------|:------------ |:---------------- |:-----------:|
| travelling_duration| int | Amount of Date | 6 |
| price | decimal| Price to Pay| 357.00 |


### Table name : insurance_detail

| **Name** | **Type** | **Description** | **Example** |
| ----------|:------------ |:---------------- |:-----------:|
| insurance_number| string | A Code Generated for Insurance Number | GTL-02291-02455-001 |
| package_id | int| ID of Insurance Package| 1 |
| start_date| date | Departure Date| 21/08/2020 |
| end_date | date | Return Date| 26/08/2020 |
| duration | int | Number of Trip Day| 6 |
| total_price| float| Number of Total Price | 357.00 |
| transaction_id| int| ID of Transaction| XX |
| title| string | Title of Name| Ms.|
| customer_firstname | string| Customer First Name| Tidanat |
| customer_lastname | string| Customer Last Name| Kumpuak |
| id_card| string| Citizen ID Card | 1234567899999 |
| birth_date| date | Date of Birth| 12/08/1997 |
| beneficially| string| Beneficially Name| Yaya Kumpuak |
| telno| string | Telephone Number | 0955166862 |
| email | string | E-mail| farz.fj@gmail.com|


### Table name : transaction

| **Name** | **Type** | **Description** | **Example** |
| ----------|:------------ |:---------------- |:-----------:|
| transaction_id| string | A Code Generated for Transaction ID | XXX |
| bank_name | string | Name of Bank Account| Kbank |
| acc_number| string | Account Number| xxxx1111 |
| amount | float| Total Price to Pay| 357.00 |
| note | string | Note | a lovely Switzerland trip |
| status| boolean | Status of Payment Transaction | Pass |
| ref_id| string| Reference ID of Transaction | xxxxx |