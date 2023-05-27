<table>
  <thead>
    <tr>
      <th>Test Case ID</th>
      <th>Test Case Description</th>
      <th>Pre-Conditions</th>
      <th>Test Steps</th>
      <th>Test Data (inputs)</th>
      <th>Expected Result</th>
      <th>Actual Result</th>
      <th>Pass/Fail</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Verify authorized user access</td>
      <td>User is not logged in</td>
      <td>1. Attempt to access each feature without authentication<br>2. Log in with valid credentials<br>3. Attempt to access each feature after authentication</td>
      <td>Valid user credentials</td>
      <td>Without authentication, access is denied. After authentication, access is granted.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>2</td>
      <td>Verify unauthorized user access</td>
      <td>User is not logged in</td>
      <td>1. Attempt to access features not available to unauthorized users</td>
      <td>-</td>
      <td>Unauthorized users should not be able to access restricted features.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>3</td>
      <td>View study materials</td>
      <td>Student is logged in</td>
      <td>1. Select a study material to view</td>
      <td>-</td>
      <td>Students can view study materials.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>4</td>
      <td>Book a meeting room</td>
      <td>Student is logged in<br>Meeting rooms available</td>
      <td>1. Select "Book Meeting Room" option from main menu<br>2. Enter IDs of 2 additional members<br>3. Verify additional members' IDs<br>4. Verify no member exceeds maximum booking<br>5. Select a meeting room<br>6. Select a date and time<br>7. Submit booking request</td>
      <td>IDs of additional members, meeting room, date, time</td>
      <td>Meeting room is successfully booked and confirmed.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>5</td>
      <td>View upcoming events</td>
      <td>User is logged in or not logged in</td>
      <td>1. Navigate to home page<br>2. Observe list of upcoming events<br>3. Click on an event to view more information</td>
      <td>-</td>
      <td>Users can view upcoming events and access event details.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>6</td>
      <td>Click on Event Banner</td>
      <td>User is logged in or not logged in</td>
      <td>1. Navigate to home page<br>2. Locate an event banner<br>3. Click on the event banner</td>
      <td>-</td>
      <td>User should be redirected to the event's page on the website.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>7</td>
      <td>Verify website availability for concurrent users</td>
      <td>-</td>
      <td>1. Simulate concurrent user traffic on the website</td>
      <td>Varying number of concurrent users</td>
      <td>Website should remain available for at least 650 concurrent users.</td>
      <td>???</td>
      <td>???</td>
    </tr>
    <tr>
      <td>8</td>
      <td>Verify website compatibility</td>
      <td>-</td>
      <td>1. Access the website using different devices such as laptops, desktops, tablets, and mobile devices</td>
      <td>Various devices</td>
      <td>Website should be designed to work on different devices.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>9</td>
      <td>Verify presence of Aguda's logo and colors</td>
      <td>-</td>
      <td>1. Navigate to various pages of the website to observe the design elements</td>
      <td>-</td>
      <td>Website should contain Aguda's logo and colors.</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td>10</td>
      <td>Create a ticket</td>
      <td>Student association member is logged in</td>
      <td>1. Click on the "Contact Us" option from the menu<br>2. Enter a title for the ticket<br>3. Enter a description of the issue<br>4. Attach relevant files to the ticket<br>5. Click on the "Submit" button</td>
      <td>Title, description, attached files</td>
      <td>A new ticket is created.</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>