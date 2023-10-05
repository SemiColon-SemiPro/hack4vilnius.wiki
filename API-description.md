# API description
## Status
<table>
  <thead>
    <tr>
      <th>No.</th>
      <th>API name</th>
      <th>Type</th>
      <th>Capability</th>
      <th>Definition</th>
      <th>Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Backend</td>
      <td>
        <table>
          <tr><td>Create</td></tr>
          <tr><td>Read</td></tr>
          <tr><td>Update</td></tr>
        </table>
      </td>
      <td>
        <table>
          <tr><td>Create applications</td></tr>
          <tr><td>Get applications</td></tr>
          <tr><td>Update applications</td></tr>
        </table>
      </td>      
      <td>
        <table>
          <tr><td>Create a new application for specific applicant.</td></tr>
          <tr><td>Provides details for stored applications.</td></tr>
          <tr><td>Provides a functionality to update application details and status.</td></tr>
        </table>
      </td>
      <td>
        <table>
          <tr><td>Analysis</td></tr>
          <tr><td>Analysis</td></tr>
          <tr><td>Analysis</td></tr>
        </table>
      </td>
    </tr>
  </tbody>
</table>

## Version control
<table>
  <thead>
    <tr>
      <th>Version no.</th>
      <th>Date of change</th>
      <th>Change summary</th>
    </tr>
  </thead>
  <tbody>
    <td>1.0-SNAPSHOT</td>
    <td>2023-10-05</td>
    <td>1. Setup</td>
  </tbody>
</table>

## API description
// TODO - To fill out for each response
<table>
  <thead>
    <tr>
      <th>Response</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Applications list</td>
      <td>List of all applications available in database.</td>      
    </tr>
    <tr>
      <td>Applications by ID</td>
      <td>Application by ID available in database.</td>      
    </tr>
    <tr>
      <td>Applicants list</td>
      <td>List of all applicants available in database.</td>      
    </tr>
    <tr>
      <td>Applicants by ID</td>
      <td>Applicant by ID available in database</td>      
    </tr>
  </tbody>
</table>

## Endpoints
// TODO - To describe endpoints
<table>
  <thead>
    <tr>
      <th>Method</th>
      <th>URL</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>GET</td>
      <td>api/v1/applications</td>      
    </tr>
    <tr>
      <td>GET</td>
      <td>api/v1/applications/{id}</td>      
    </tr>
    <tr>
      <td>POST</td>
      <td>api/v1/applications/{id}</td>      
    </tr>
    <tr>
      <td>PUT</td>
      <td>api/v1/applications/new</td>      
    </tr>
    <tr>
      <td>GET</td>
      <td>api/v1/applicants</td>      
    </tr>
    <tr>
      <td>GET</td>
      <td>api/v1/applicants/{id}</td>      
    </tr>
  </tbody>
</table>
