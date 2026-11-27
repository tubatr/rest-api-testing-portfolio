Booking API Test Cases

TC-BOOKING-001: Retrieve All Bookings

Test Objective: Verify that the API returns a list of existing booking IDs.

Request Details

* Method: GET
* Endpoint: /booking
* Request URL: https://restful-booker.herokuapp.com/booking

Expected Result

* Status code: 200 OK
* Response should be a JSON array.
* Each array element should contain a bookingid field.

Actual Result

* Status code: 200 OK
* Response returned a JSON array.
* Each object contained a bookingid field.

Test Status: PASS