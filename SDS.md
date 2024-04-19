## Use Case: Searching for Hotels

### Scenario:
As a user, I want to search for hotels in a specific location and view the search results.

### Preconditions:
- The user is logged into the system.
- The user is on the homepage of the application.

### Main Success Scenario:
1. **Search for Hotels:**
   - The user fills in the location field with the desired destination, for example "Chittagong".
   - The user clicks on the search button.
   - The system retrieves and displays a list of hotels available in the specified destination, "Chittagong".
   - The system displays a message indicating the successful retrieval of hotel search results, for example "Hotels found in Chittagong".
   - The system displays the names of hotels found in Chittagong, such as "Chittagong Getaways".




### Postconditions:
- The user can view the list of hotels available in the specified destination.
- The user can proceed with further actions such as viewing hotel details, making bookings, or refining the search criteria.

### Exceptions:
- **Technical Failure**: If there is a technical issue (e.g., server error, database connection error) during the search process, the system displays a generic error message and logs the issue for further investigation.
- **Unauthorized Access**: If the user is not authenticated or their session expires during the search process, the system redirects them to the login page and prompts them to log in again.
- **Invalid Location**: If the user enters an invalid or unrecognized location, the system may display an error message prompting the user to enter a valid location.
- **No Hotels Found**: If there are no hotels available in the specified destination, the system may display a message indicating that no hotels were found and suggest alternative destinations or refine the search criteria.
- **No Internet Connection**: If the user's device loses internet connectivity during the search process, the system may display a message indicating the inability to perform the search due to a lack of internet connection.



## Use Case: Hotel Room Booking

## Actors
- Guest: The person who wants to book a hotel room.

## Preconditions
- Guest is on the hotel website.
- The hotel management system is operational and has available room data.

## Postconditions
- The guest successfully books a room and receives a confirmation.

## Scenario
- **Guest successfully books a room:**
  1. Samiul plans a weekend getaway and visits the hotel website to book a room.
  2. He selects her desired check-in and check-out dates, chooses a room type, and enters the number of guests.
  3. The system displays available rooms, and Emily selects a room with a view.
  4. He enters her personal details and payment information.
  5. The system confirms the booking, and Samiul receives a booking confirmation email with her reservation details.
- **Room not available for selected dates:**
  1. Samiul wants to book a room for a last-minute trip.
  2. He selects his desired dates, but the system notifies him that no rooms are available for those dates due to high demand.
  3. Samiul adjusts his travel dates or explores alternative accommodations.

- If the selected room is not available for the specified dates:
  1. System notifies the guest and suggests alternative room options or dates.
  2. Guest may choose another available room or adjust their booking dates.
- If there is an issue with payment processing:
  1. System notifies the guest about the payment issue.
  2. Guest may review and update their payment information or choose an alternative payment method.

## Exception
- If there is a system error or technical issue during the booking process:
  1. System displays an error message and prompts the guest to try again later or contact customer support for assistance.
- If the guest decides to cancel the booking before final confirmation:
  1. System allows the guest to cancel the booking without any charges.


## Use Case: Canceling a Reservation

## Actors
- Guest: The person who wants to cancel their reservation.

## Preconditions
- Guest has an existing reservation.
- The hotel management system is operational.

## Postconditions
- The guest's reservation is successfully canceled, and any associated charges are refunded if applicable.

## Scenario
- **Guest cancels a reservation before the cancellation deadline:**
  1. Samiul realizes he needs to change his travel plans and decides to cancel her hotel reservation.
  2. He logs into his account on the hotel website and navigates to the "My Reservations" section.
  3. Samiul selects the reservation he wants to cancel and confirms the cancellation request.
  4. The system processes the cancellation and updates the reservation status to "Canceled."
  5. Samiul receives a cancellation confirmation email and any prepaid charges are refunded to his(if applicable) account.
- **Guest attempts to cancel a reservation after the cancellation deadline:**
  1. Samiul tries to cancel his hotel reservation, but the cancellation deadline has passed.
  2. The system notifies him that he cannot cancel the reservation online due to the deadline.
  3. Samiul contacts customer support and explains his situation.
  4. A customer support representative informs Samiul about the cancellation options available after the deadline, which may include penalties.

- If the guest wishes to cancel the reservation but cannot access their account:
  1. Guest contacts customer support and provides necessary reservation details for assistance with cancellation.
  2. Customer support representative cancels the reservation on behalf of the guest.
- If the guest wishes to modify rather than cancel the reservation:
  1. Guest navigates to the reservation details and selects the option to modify.
  2. System allows the guest to update reservation details such as dates or room type, without canceling the reservation entirely.

## Exception
- If the reservation has already passed the cancellation deadline:
  1. System notifies the guest that they cannot cancel the reservation online due to the cancellation deadline.
  2. Guest may contact customer support to inquire about cancellation options, which may be subject to penalties.
- If there is a technical issue preventing the cancellation process:
  1. System displays an error message and prompts the guest to try again later or contact customer support for assistance.



## Use Case: Adding A New Hotel

## Actors
- Guest: The person who wants to find and book a hotel room.

## Preconditions
- The guest is on the hotel website.
- The hotel management system is operational and the guest has access to add their desired hotel details according to their needs.

## Postconditions
- The guest is presented with a list of available rooms matching their search criteria.

## Scenario
- **Guest wants a suitable hotel according to their needs:**
  1. Maisha plans a vacation and visits the hotel website to search for available rooms that fulfill her requirements.
  2. She enters her desired hotel name, city name, country name, price per night, star rating, type of hotel, adding other facilities, and the number of guests. Also, she can upload the images of her required hotel and hotel room.
  3. The system retrieves her selected data and saves the information.
  4. Then Maisha can see the requirements that she added on the Hotel’s web page.

## Exception
- If a system error or technical issue is preventing the search functionality from working properly:
  1. The system displays an error message informing the guest about the issue.
  2. The guest may try again later or contact customer support for assistance.

## Use Case: Viewing My hotels

## Actors
- Guest: The person who wants to find and book a hotel room.

## Preconditions
- The guest is on the hotel website.
- The hotel management system is operational and the guest has access to add their desired hotel details according to their needs.

## Postconditions
- The guest is presented with a list of available rooms matching their search criteria.

## Scenario
- **Guest successfully added their desired hotel:**
  1. After successfully adding her required hotel she can now view the desired hotels in the View Hotel page.
  2. Here she can see some cards that will let her show the descriptions of the hotels she wants including the hotel name, city name, price per night, guest counting, rate of each hotel, and budget. 
  3. Inside the cards there is a view details button which will bring her back to the manage hotel page and display the descriptions of the hotels.
  4. There she can also delete the information if she wants after clicking the delete button.
  5. After she deletes any information she will receive a confirmation.

## Exception
- If a system error or technical issue is preventing the search functionality from working properly:
  1. The system displays an error message informing the guest about the issue.
  2. The guest may try again later or contact customer support for assistance.

## Use Case: Editing My Hotels

## Actors
- Guest: The person who wants to find and book a hotel room.

## Preconditions
- The guest is on the hotel website.
- The hotel management system is operational and the guest has access to add their desired hotel details according to their needs.

## Postconditions
- The guest is presented with a list of available rooms matching their search criteria.

## Scenario
- **Guest has to edit their given requirements:**
  1. If Maisha wants to edit some of her information she has to select one of her desired hotels by clicking the view details button and that will take her to a new page which is the Edit page.
  2. On that page she can edit any of her given information including the hotel name, city name, price per night, guest counting, rate of each hotel, and budget. 
  3. She can also delete the images that she gave previously and add new ones.
  4. After completing the editing she can hit the save button which will let her save the changes and after refreshing the page she can see the changes and updates she made on the page.


## Exception
- If a system error or technical issue is preventing the search functionality from working properly:
  1. The system displays an error message informing the guest about the issue.
  2. The guest may try again later or contact customer support for assistance.
