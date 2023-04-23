## Book a meeting room
<table>
    <tr>
      <th>Name</th>
      <td>Book a meeting room</td>
    </tr>
    <tr>
      <th>Brief Description</th>
      <td>The process of booking a meeting room on the student member association</td>
    </tr>
    <tr>
      <th>Actors</th>
      <td>Association member</td>
    </tr>
    <tr>
      <th>Preconditions</th>
      <td>The actor is logged in to the website after being authenticated and there must be available meeting rooms to book</td>
    </tr>
    <tr>
      <th>Basic Flow</th>
      <td>
        1. The actor selects the "Book Meeting Room" option from the website's main menu.<br>
        2. The actor enters IDs of 2 additional members.<br>
        3. The system verifies the IDs of additional members.<br>
        4. The actor selects the desired meeting room from a list of available meeting rooms.<br>
        5. The actor selects the date and time from a calendar that shows only the available dates and times<br>
        6. The actor submits the booking requests<br>
        7. The actor receives confirmation on the website and via email.<br>
      </td>
    </tr>
    <tr>
      <th>Alternate Flow</th>
      <td>-</td>
    </tr>
    <tr>
      <th>Exception Flow</th>
      <td>
        2a. At least one of the members exceeded the maximum limit per week.<br>
        - The system informs the actor and doesn't allow to proceed until valid ID is given.<br>
        3a. At least one of the IDs entered is invalid or not a member of the association.<br>
        - The system informs the actor and doesn't allow to proceed until valid ID is given.<br>
        5a. If there is an error in the booking process, such as a server or network failure, the actor is prompted to retry or contact support.
      </td>
    </tr>
    <tr>
      <th>Post Conditions</th>
      <td>The meeting room is booked and reserved for the selected date and time in the DB.</td>
    </tr>
</table>

<br><br>

## Create a ticket
<table>
    <tr>
      <th>Name</th>
      <td>Create a ticket</td>
    </tr>
    <tr>
      <th>Brief Description</th>
      <td>The process of creating a ticket in the association's website.</td>
    </tr>
    <tr>
      <th>Actors</th>
      <td>Student association member</td>
    </tr>
    <tr>
      <th>Preconditions</th>
      <td>The actor is logged in to the website after being authenticated</td>
    </tr>
    <tr>
      <th>Basic Flow</th>
      <td>
        1. The actor clicks on the "Contact Us" option from the menu.<br>
        2. The actor enters a title for the ticket.<br>
        3. The actor enters a description of the issue.<br>
        4. The actor attaches any relevant files to the ticket (not mandatory).<br>
        5. The actor clicks on the "Submit" button.<br>
        6. The actor receives a confirmation popup.<br>
        7. The system's admin receives the ticket.
      </td>
    </tr>
    <tr>
      <th>Alternate Flow</th>
      <td>
         -
      </td>
    </tr>
    <tr>
      <th>Exception Flow</th>
      <td>
        2a. The actor does not enter a title for the ticket.<br>
          -The system will prompt the actor to enter a title.<br>
        3a. The actor does not enter a description of the issue.<br>
          -The system will prompt the actor to enter a description.<br>
        4a. The actor does not attach any files to the ticket.<br> 
          -The system will allow the actor to submit the ticket without any files.<br>
        4b. The actor uploads 2 or more identical files.<br> 
          -The system will notify him and accept only one.
      </td>
    </tr>
    <tr>
      <th>Post Conditions</th>
      <td>
      - A new ticket is created in the student association's ticket system and Database.<br>
      - The student association staff will review the ticket and respond to the actor as soon as possible.
      </td>
    </tr>
</table>

<br><br>

## View events
<table>
    <tr>
      <th>Name</th>
      <td>View events</td>
    </tr>
    <tr>
      <th>Brief Description</th>
      <td>The process of viewing upcoming events in the association's website.</td>
    </tr>
    <tr>
      <th>Actors</th>
      <td>
- Student association member
- Non-member
</td>
    </tr>
    <tr>
      <th>Preconditions</th>
      <td>The actor is logged in to the website or is not logged in.</td>
    </tr>
    <tr>
      <th>Basic Flow</th>
      <td>
       1. The actor sees a list of upcoming events on the home page.<br>
       2. The actor can click on an event to see more information about it.
      </td>
    </tr>
    <tr>
      <th>Alternate Flow</th>
      <td>-</td>
    </tr>
    <tr>
      <th>Exception Flow</th>
      <td>
        1a. If there are no upcoming events, the actor will see a message stating that there are no upcoming events.
      </td>
    </tr>
    <tr>
      <th>Post Conditions</th>
      <td>-</td>
    </tr>
</table>