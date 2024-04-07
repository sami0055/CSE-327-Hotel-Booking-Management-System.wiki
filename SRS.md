
# Software Requirements Specification for Hotel Management System(Hotel Lagbo?)

Prepared by:

Md. Samiul Alim - 2121212042

Maisha Rahman - 2122153042

Samin Bin Rahman Zihad - 2122445642

MD. Mazharul Haque Tumul - 1813496042 

**North South University**  
Software Engineering (CSE - 327)  
6 April 2024  

## Contents

1. Revision History
2. Introduction
3. Overall Description
4. Requirements
   - Functional Requirements
   - Non-Functional Requirements
5. Appendices
   - Glossary

## 1. Revision History

| Revision | Date       | Author(s)           | Description                  |
|----------|------------|---------------------|------------------------------|
| 1.0      | 6-04-2024  | Md. Samiul Alim     | Initial Draft                |
| 2.0      | 6-04-2024  | Maisha Rahman       | Reviewed and Updated         |
| 3.0      | 6-04-2024  | Mazharul Tumul      | Further Enhancements         |
| 4.0      | 6-04-2024  | Samin Bin Rahman    | Final Revision and Approval  |

## 2. Introduction

Welcome to Hotel Management System (HMS), your all-in-one solution for efficient hotel operations. Designed to streamline tasks such as reservation management, guest services, and billing, HMS empowers hotels to deliver exceptional guest experiences while optimizing internal processes. With its user-friendly interface and comprehensive features, Hotel Management System is the ultimate tool for modern hoteliers striving for excellence in hospitality.

### 2.1 Purpose

The purpose of the Hotel Management System website is to create a one-stop online spot for everyone involved in running or staying at a hotel. It helps hotel owners, managers, staff, and guests easily handle hotel tasks and find important information. By offering features like booking rooms online, managing reservations, checking room availability, collecting guest feedback, and handling billing, the website makes hotel operations smoother. It aims to make guests happier, boost hotel earnings, and improve communication among staff. In the end, the website aims to make hotel management easier and keep guests satisfied and coming back.

### 2.2 Intended Audience

- Developers
- Project Testers
- Marketing Department

### 2.3 Intended Use

**For Developers:**
This SRS enables developers to grasp the project's essence effortlessly, determine which areas demand greater attention, identify aspects requiring enhancement, and explore potential avenues for integrating new features or functionalities in future updates.

**For Project Testers:**
Utilizing this SRS, testers can methodically assess the software in alignment with specified requirements. This structured approach streamlines testing by providing testers with clear indications of where to focus their efforts and what errors or bugs to scrutinize.

**Marketing Department:**
The Marketing Department can utilize this SRS to gain insights into the project's promotional aspects, understand its features, and comprehend how these features will benefit clients or users.

### 2.4 Product Scope

The Hotel Management System is a web-based application designed to cater to the needs of hotel guests and staff. It is a new, ground-up development aimed at providing various features to streamline hotel operations and enhance guest experiences.

**Benefits of this hotel management system include:**
1. Guests can make room reservations online.
2. Guests can view and compare room rates and amenities.
3. Guests can request additional services such as room cleaning, room service, or laundry.
4. Guests can provide feedback and reviews about their stay.
5. Staff can manage room availability, bookings, and guest requests efficiently.
6. Staff can access guest information and preferences to personalize their experiences.
7. Management can generate reports on occupancy rates, revenue, and guest satisfaction.
8. Management can streamline administrative tasks such as payroll and inventory management.

**Objectives:**
- Provide seamless online booking and management services for guests.
- Offer convenient and efficient communication channels between guests and hotel staff.

**Goals:**
- Ensure that every guest receives exceptional service during their stay.
- Provide guests with instant access to hotel facilities and amenities through online booking and management services.
- Provide guests with online tips and recommendations, saving them time during their stay.

### 2.5 Risk Definition

1. Unstable network connection may disrupt communication between users and the system.
2. Too many server requests may overwhelm the server, affecting system performance.
3. High user traffic may lead to server congestion, causing delays in system response.

## 3. Overall Description

### 3.1 User Classes and Characteristics

This web application will function as a hotel management system, catering to two main user classes:

**Service Seekers:**
- Travelers looking to book hotel rooms.
- Individuals seeking information about hotels (hotel name, location, price, rating, etc.).

**Service Providers:**
- Hotel administrators responsible for managing hotel listings, reservations, and guest information.

### 3.2 User Needs

**Service Seekers:**
- Search for hotels based on various criteria (location, price, ratings, etc.).
- View detailed information about hotels, including photos, descriptions, and ratings.
- Book hotel rooms securely online.
- Manage existing reservations (cancellation, modification).
- Access special offers and promotions.

**Service Providers:**
- Add, edit, and manage hotel listings.
- Set room rates and availability.
- Process online reservations and cancellations.
- Communicate with guests through the platform.
- Track bookings and occupancy rates.
- Manage guest information securely.

### 3.3 Operating Environment

**Accessibility:** The system should be accessible on any device with a web browser (desktop, laptop, tablet, smartphone).

**Database:** A robust database management system MongoDB will be chosen to store hotel information, user data, and reservations.

**Platform:** The system will be built using a scalable web development framework React.js for the frontend and Node.js with Express.js for the backend. JavaScript will be the chosen programming language for development.

### 3.4 Constraints

- Development timeline: 2 months
- Development language: JavaScript
- Operating environment: Windows

### 3.5 Assumptions

- Users have basic computer literacy and internet browsing skills.
- Users have devices with internet connectivity.
- Users are comfortable using online platforms for transactions.

## 4. Requirements

### 4.1 Functional Requirements
**1. Sign Up:**
As a guest, I want to sign up for an account so that I can access booking and reservation features.

**Confirmation:**
1. When I navigate to the sign-up page, I should see input fields for entering my personal information such as name, email address, and password.
2. The system should validate the entered email address to ensure it is in the correct format and not already registered.
3. I should be able to choose a secure password and see real-time feedback on its strength.
4. After submitting the sign-up form, I should receive a confirmation email to verify my email address.
5. Upon clicking the verification link in the email, my account should be successfully created, and I should be redirected to the login page.

**2. Log in:**
As a user, I want to log in to my account to access personalized features and manage my bookings.

**Confirmation:**
1.When I navigate to the login page, I should see input fields for entering my email address and password.
2. After entering my credentials, the system should authenticate my identity and log me in if they are correct.
3. If I enter invalid credentials, I should see an error message indicating that the login attempt failed.
4. Upon successful login, I should be redirected to my dashboard or profile page where I can access personalized features and manage my bookings.
5. The system should provide an option for me to reset my password if I forget it, by sending a password reset link to my registered email address.
5. After clicking the password reset link in the email, I should be redirected to a page where I can securely reset my password and regain access to my account.

**3. Search:**
As a user of the hotel management system, I want to efficiently find specific guest information, so that I can quickly assist guests, manage reservations, and provide better customer service.

**Confirmation:**
1. As a user, I should be able to access the search feature easily from the main navigation menu or a prominently displayed button.
2. The search feature should allow me to input various search parameters such as guest name, reservation ID, room number, check-in/check-out dates, etc.
3. Upon entering search criteria, the system should provide real-time suggestions or auto-complete options to streamline the search process.
4. The search results should be displayed in a clear and concise format, showing relevant guest details like name, contact information, reservation status, and room details.
5. The search results should be sortable and filterable based on different criteria such as guest name, reservation dates, room type, etc.
6. Clicking on a search

 result should take me to a detailed view of the guest's information, including reservation history, special requests, and billing details.
7. The search feature should be fast and responsive, ensuring minimal wait times for retrieving search results, even with a large database.
8. Error handling should be implemented effectively, providing clear feedback in case of invalid search queries or system errors.
9. The search feature should maintain user privacy and data security, ensuring that only authorized personnel can access sensitive guest information.
10. The search feature should be intuitive and user-friendly, requiring minimal training for users to navigate and utilize effectively.

**4. Booking a Hotel Room:**
As a traveler/User, I want to be able to book a hotel room easily, so that I can secure accommodation for my trip.

**Confirmation:**
1. As a user, I should be able to access the hotel booking feature from the main navigation menu or a prominently displayed button on the website or application.
2. The booking process should be intuitive and user-friendly, guiding me through each step clearly.
3. The system should allow me to specify my check-in and check-out dates, as well as the number of guests and rooms required.
4. I should be able to view available rooms based on my search criteria, including room types, rates, and amenities.
5. The system should provide real-time availability information, ensuring that I can see up-to-date room availability.
6. I should be able to select a room and review its details, including room features, photos, and any special offers or promotions.
7. The booking process should allow me to add any special requests or preferences, such as a specific floor or room location.
8. Upon selecting a room, the system should display a summary of the booking, including the total cost, taxes, and any additional fees.
9. I should be able to review and confirm my booking details before making payment.
10. The system should support secure payment processing, accepting various payment methods and ensuring the confidentiality of my payment information.
11. After completing the booking, I should receive a confirmation email or message with my booking details and any relevant information about my stay.
12. The booking feature should be accessible and responsive across different devices, including desktop computers, tablets, and smartphones.
13. The system should handle booking requests efficiently, ensuring that multiple users can book rooms simultaneously without conflicts or errors.
14. In case of any issues or questions during the booking process, the system should provide access to customer support or assistance options.

**5. Cancelling a Reservation:**
As a guest/user, I want to be able to cancel my booking easily and without hassle, so that I can adjust my plans or accommodate unforeseen circumstances.

**Confirmation:**
1. As a user, I should be able to access the cancellation feature from the hotel's website, or by contacting customer support directly.
2. The cancellation process should be straightforward and clearly indicated within the booking management section of the website or app.
3. Upon accessing the cancellation feature, I should be prompted to provide my reservation details for verification purposes.
4. The system should validate my reservation details and confirm that the reservation is eligible for cancellation based on the hotel's cancellation policy.
5. If my reservation is eligible for cancellation, I should be presented with the cancellation options available, including any potential cancellation fees or penalties.
6. The system should provide a clear breakdown of any applicable fees or penalties associated with cancelling my reservation.
7. I should have the option to proceed with the cancellation and receive a confirmation message or email once the cancellation is processed.
8. If I cancel my reservation within the allowable timeframe specified by the hotel's cancellation policy, the system should offer to retain my reservation details for future use or provide me with a credit for a future stay.
9. As a regular customer, the cancellation process should allow me to cancel my reservation without incurring any cancellation fees or penalties, regardless of the cancellation policy for regular guests.
10. In case of any issues or questions during the cancellation process, the system should provide access to customer support or assistance options for further help and clarification.

**6. Adding a New Hotel:**
As a user, I want to add a new hotel to the system, including its name, location, amenities, and photos, so that I can manage the hotel's information and make it available to stay as a guest.

**Confirmation:**
- The system should provide a form to enter the hotel's name, city name, country name, and description.
- The user should enter the price per night as their budget.
- The user must select a star rating from 1 to 5 and select the type of hotel they want to classify.
- Moreover, the system should add a set of checkboxes for facilities, and the users should enter the number of guests that a room can hold.
- The system should allow uploading multiple photos showcasing the hotel's exterior, interior, and amenities.
- The system should offer a way to select various amenities from a predefined list or add new ones.
- Upon saving, the system should display a confirmation message and add the new hotel to the list.

**7. Viewing List of Hotels:**
As a user, I want to view a list of all hotels in the system, including their details and basic occupancy information, so that I can easily access and manage hotel data.

**Confirmation:**
- The system should display a list of all hotels with their names, city, budget, price per night, guest count, and a star rating.
- Each hotel listing should be clickable to view more details, including description, photos, and room availability.
- The system may show a basic occupancy indicator (e.g., green for available rooms, red for full) for a quick overview.

**8. Editing Hotel Information:**
As a user, I want to edit the information of an existing hotel, such as its name, description, images, price per night, and rating so that I can change the hotel's details according to my preference and comfort.

**Confirmation:**
- The system should allow searching for a specific hotel by name or by any of the details.
- When a hotel is selected, the system should display a detailed view with editable fields for name, city, description, price per night, rating, guest count, and images.
- The system should save any changes made to the hotel's information and update the list accordingly.

**9. Online Payment:**
As a hotel user, I want to pay my rent through online payment so that it will be easier for customers.

**Confirmation:**
1. System should provide mobile banking options including PayPal, Bkash, Nagad, etc.
2. System should provide options for card payments including Visa, Master credit, debit, etc.
3. System should provide options for cardless payments including direct payments through online banking.

**10. Discounts:**
As a user, I want to know about discounts during rush hours or based on several conditions.

**Confirmation:**
- System should provide information during rush hours whether any person gets discounts or not or how much the person will get depends on several conditions.
- System should provide discounts to old customers and coupon holders.

**11. Filtering Rooms and Rental Services:**
As a user, I want to filter out rooms and rental services according to my needs.

**Confirmation:**
1. System should give options for filtered search based on budget.
2. System should give options for filtered search based on time, persons, or duration of stay, and price range.
3. System should show recommended staying options for users based on their needs.

**12. Feedback Options:**
As a user, I want feedback options for my personal experience.

**Confirmation:**
- System should show options for customer user feedback.
- System should provide a complaint box for customers about their staying experience and getting quality services.
- System should provide star-rating options for users.

### 4.2 Non-Functional Requirements

**Performance Requirement:**
- Response to any user interactions should be completed within 3 seconds.
- The system should have the capability of handling multiple users at the same time while maintaining optimal speed.

**Security Requirements:**
- User passwords and information should be stored in a secured database.
- The payment transaction system should be secured.
- The system should prevent any unauthorized entry by managing user sessions securely.

**Error Handling:**
- Errors should be managed by the Operating System(OS) to prevent data loss and long downtime period. If any problems occur, the system should provide user-friendly error messages and it should tell the user the right path of the solution.

**Safety Requirements:**
- The system shouldn't do any types of actions that could leak sensitive information of the users.

**Usability:**
- The user interfaces should be user-friendly, easy to understand, and navigable for users.

## 5. Appendices

### Appendix A: Glossary

**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

**Online_Payment:** This is a system where the users will be able to pay their payments via digital banking systems like bKash, NAGAD or they can also choose to pay in via their respective banks.

 