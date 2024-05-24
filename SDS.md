## Use Case: Searching for Hotels

## Actor:
As a user, I want to search for hotels in a specific location and view the search results.

## Preconditions:
- The user is logged into the system.
- The user is on the homepage of the application.

## Main Success Scenario:
1. **Search for Hotels:**
   - The user fills in the location field with the desired destination, for example "Chittagong".
   - The user clicks on the search button.
   - The system retrieves and displays a list of hotels available in the specified destination, "Chittagong".
   - The system displays a message indicating the successful retrieval of hotel search results, for example "Hotels found in Chittagong".
   - The system displays the names of hotels found in Chittagong, such as "Chittagong Getaways".




## Postconditions:
- The user can view the list of hotels available in the specified destination.
- The user can proceed with further actions such as viewing hotel details, making bookings, or refining the search criteria.

## Exceptions:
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


## Use Case: Online Hotel Payment
## Actors
- Guest: The person who wants to pay for their hotel stay.
## Preconditions
- The guest has a confirmed hotel reservation.
- The guest is logged in to their account on the hotel website or a booking platform.
- The hotel's online payment system is operational and secure.
## Postconditions
- The guest's hotel stay is successfully paid for.
- The guest receives a confirmation email or receipt for their payment.
## Scenario
1. Guest selects payment method: The guest views their reservation details and selects the "Make Payment" option. They are presented with a list of available online payment methods, including:

- Mobile Wallets: PayPal, Bkash, Nagad, etc.
- Card Payments: Visa, Mastercard (credit and debit)
Direct Online Banking: Secure connection for payments through the guest's bank
2. Guest enters payment details: Depending on the chosen method, the guest securely enters their payment information, such as:

Login credentials for mobile wallets
Card number, expiration date, and CVV code
Online banking login information (within a secure environment)
3. System validates and processes payment: The system securely transmits the payment information to the payment processor for validation and authorization.

Upon successful authorization, the system captures the payment and marks the reservation as paid.

4. Guest receives confirmation: The guest receives a confirmation email or message on the platform notifying them that their payment has been successful. They may also have access to a downloadable receipt.

## Exception
- If the payment is declined by the payment processor, the guest is notified and prompted to choose a different payment method or contact the hotel for assistance.
- If a system error occurs during the payment process, the guest is informed and advised to try again later or contact the hotel.

## Use Case: Identifying Hotel Discounts
## Actors
- Guest: The person searching for a hotel room.
## Preconditions
- The guest is on the hotel website or a booking platform.
- The hotel's discount rules are configured in the system.
## Postconditions
- The guest is presented with the applicable discounts (if any) based on their search criteria and eligibility.
## Scenario
1. Guest defines search criteria: The guest enters their desired location, travel dates, and number of guests.

2. System identifies potential discounts: The system analyzes the guest's search criteria against pre-defined discount rules. These rules may include:

- Time-based Discounts: Discounts offered during specific periods, such as weekdays, weekends, or off-season.
- Length of Stay Discounts: Discounts for longer stays (e.g., weekly or monthly rates).
- Loyalty Program Discounts: Discounts offered to returning guests based on their membership tier.
- Promotional Codes: Discounts applied upon entering a valid coupon code.
3. System displays applicable discounts: If any discounts apply, the system highlights them during the search results or on the booking page. This may include information such as:

- Discount percentage or amount
- Eligibility requirements (e.g., minimum stay, specific room type)

4. Guest selects room and discount (optional): If a discount applies and the guest chooses to take advantage of it, they can select the desired room while confirming the discount is applied.

## Exception
- If the system encounters an error while retrieving discount information, the guest is informed and advised to contact the hotel for assistance.


## Use Case: Providing Hotel Feedback
## Actors 
- Guest: The person who recently stayed at the hotel.
## Preconditions
The guest has completed their hotel stay.
The guest has access to the hotel's feedback system (e.g., online survey, email invitation).
## Postconditions
The guest submits their feedback about their hotel experience.
The hotel receives valuable insights to improve guest satisfaction.
## Scenario
1. Guest receives feedback request: After checkout, the guest receives a notification through email or within the hotel app inviting them to provide feedback.

2. Guest chooses feedback method: The system offers various options for the guest to share their experience, such as:

- Online Survey: A user-friendly online questionnaire with multiple-choice questions, rating scales, and open-ended sections for comments.
- Email Feedback: An email address dedicated to receiving guest feedback, allowing guests to express their experience in detail.
- In-app Feedback: A built-in feedback form within the hotel's mobile app for convenient on-the-go feedback.
3. Guest provides feedback: Depending on the chosen method, the guest can provide feedback through:

Selecting star ratings for various aspects like cleanliness, service, amenities.
Answering multiple-choice questions regarding their stay experience.
Writing detailed comments about their stay, including positive aspects, areas for improvement, and suggestions.

4. System collects and stores feedback: The hotel's system securely collects and stores all guest feedback for analysis.

## Exception:
	If any system failure occurs during feedback submission process:
1. System will display error message as try again after sometime
2. System will give an option as send crash report 



## Use Case: Filtering Rooms and Rental Services Based on customer requirements
## Actors 
- Guest: The person searching for a hotel room or rental service.
## Preconditions
The guest is on the hotel website or a booking platform with access to search functionalities.
The system has access to a database of available rooms and rental services.
## Postconditions
The guest is presented with a refined list of options that match their specific needs and preferences.
Scenario
1. Guest defines search criteria: The guest starts by entering their desired location and travel dates.

2. System displays initial results: The system displays a preliminary list of available rooms or rental services based on the location and dates.

3. Guest applies filters: The guest utilizes the provided filtering options to narrow down the results according to their preferences. These filters might include:

- Budget: A price range slider or specific price per night options.
- Time: Ability to filter by arrival and departure times (if applicable).
- Persons: Option to specify the number of guests staying.
- Duration of Stay: Filter by minimum or maximum stay length.
- Other Preferences (optional): Additional filters based on specific needs, such as room type (e.g., king bed, multiple bedrooms), amenities (e.g., pool, Wi-Fi), or property type (e.g., hotel, apartment).
4. System refines results: The system dynamically updates the search results based on the applied filters, showing only options that meet all the guest's criteria.

5. Guest selects a room/rental service (optional): Once satisfied with the filtered options, the guest can choose a specific room or rental service for further details and booking.

## Exception: 
	If any system failure occurs during filtering process:
1.System will show an error message as expected results are currently unavailable or services in these range are unavailable

2. System will give option and show a message as for further assistance and exclusive services please contact with reception or manager

3. System will show contact options as phone numbers or other options for contact 


## Use Case Diagram:

![UsecaseDiagram drawio (4) (1)](https://github.com/BunnyWarlock/CSE327-team-project-Ecommerce-Website/assets/83569514/083ca0c9-f88d-4713-9b0c-f7c56bf91664)
## Sequence Diagram
![sequencediagram drawio (1)](https://github.com/sami0055/CSE-327-Hotel-Booking-Management-System/assets/83569514/dd0ba1d1-2cab-474b-a4d7-815a213e14d7)


## Class Diagram
![Class_Diagram_cse-327 drawio](https://github.com/sami0055/CSE-327-Hotel-Booking-Management-System/assets/83569514/dfdc2ae4-0cc7-4803-b9fa-1c488990dfbc)
