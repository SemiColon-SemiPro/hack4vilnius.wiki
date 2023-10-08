### Request
#### Query parameters
None.
****
Examples:
> ```/api/v1/applications/new```
#### Request body
None
****
Examples:
> 
```

{
	"applicantDetails": {
		"personalNumber": "94u0943u5",
		"firstName": "John",
		"lastName": "Doe",
		"email": "john.doe@example.com",
        "dateOfBirth": "01/01/2000",
		"phoneNumber": "+1234567890",
		"disabilityLevel": 1,
		"householdIncome": 5,
		"sizeOfOccupiedProperty": 25.5,
		"address": {
			"city": "How",
			"district": "deep",
			"street": "is",
			"houseNumber": "your",
			"flatNumber": "love",
			"zipCode": "it"
		}
	},
	"familyMembers": {
		"count": 2,
		"familyDetails": [
			{
				"firstName": "Default Name",
				"lastName": "Default Last Name",
				"dateOfBirth": "01/01/2000",
				"disabilityLevel": 3
			},
			{
				"firstName": "Default Name",
				"lastName": "Default Last Name",
                "dateOfBirth": "01/01/2000"
			}
		]
	},
	"applicationType": {
		"youngFamily": false,
		"tenantsOfSocialHousing": true
	}
}

```
#### Request parameters
<table>
  <thead>
    <tr>
      <th>Param</th>
      <th>In</th>
      <th>Datatype</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td> </td>
      <td> </td>      
      <td> </td>      
      <td> </td>      
    </tr>
  </tbody>
</table>

### Response
```
{
"applicantDetails": {
		"personalNumber": "94u0943u5",
		"firstName": "John",
		"lastName": "Doe",
		"email": "john.doe@example.com",
		"phoneNumber": "+1234567890",
		"disabilityLevel": 1,
		"householdIncome": 5,
		"sizeOfOccupiedProperty": 25.5,
		"address": {
			"city": "How",
			"district": " deep",
			"street": "is",
			"houseNumber": "your",
			"flatNumber": "love",
			"zipCode": "it"
		}
	},
	"familyMembers": {
		"count": 2,
		"familyDetails": [
			{
				"firstName": "Default Name",
				"lastName": "Default Last Name",
				"dateOfBirth": "01/01/2000",
				"disabilityLevel": 3
			},
			{
				"firstName": "Default Name",
				"lastName": "Default Last Name",
				"dateOfBirth": "01/01/2000"
			}
		]
	},
	"applicationType": {
		"youngFamily": false,
		"tenantsOfSocialHousing": true
	},
  "errors": {
        "code": "404",
        "message": "No applications available"
  }
}
```
#### Response parameters
<table>
  <thead>
    <tr>
      <th>Param</th>
      <th>Datatype</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Id</td>
      <td>String</td>      
      <td>UUID of the application.</td>           
    </tr>    
    <tr>
      <td>Applicant</td>
      <td></td>      
      <td> Details of the applicant
        <table>
          <tr>
            <td>Name</td>          
            <td>String</td>          
            <td>Name of the applicant</td>          
          </tr>
          <tr>
            <td>Name</td>          
            <td>String</td>          
            <td>Name of the applicant</td>          
          </tr>
          <tr>
            <td>Name</td>          
            <td>String</td>          
            <td>Name of the applicant</td>          
          </tr>
        </table>
      </td>           
    </tr>
  </tbody>
</table>

### Error Codes
<table>
  <thead>
    <tr>
      <th>Code</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>400</td>
      <td>Bad Request</td>             
    </tr>    
    <tr>
      <td>401</td>
      <td>Not authorized</td>             
    </tr>  
    <tr>
      <td>404</td>
      <td>Not found</td>             
    </tr>  
    <tr>
      <td>500</td>
      <td>Internal Server Error</td>             
    </tr>  
  </tbody>
</table>
