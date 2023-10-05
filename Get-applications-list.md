### Request
#### Query parameters
None.
****
Examples:
> ```/api/v1/applications```
#### Request body
None
****
Examples:
> ```{}```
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
  {
    "id": "4c694167-d26c-46c8-8988-c4b01fd5f13a",
    "applicant": {
        "name": "First",
        "surname": "Last",
        "nationality": "Lithuanian",
        "address": {
            "street": "Street name",
            "houseNumber": 12,
            "flatNumber": "A",
            "city": "Vilnius",
            "zipCode": "10001"
            "region": "Vilniaus rajonas"
        },
    "status": "In progress"
    }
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
