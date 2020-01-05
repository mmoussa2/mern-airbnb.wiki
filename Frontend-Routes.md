the components organization:

* Root
  * App
     - NavBar
     - ( components )
     - Footer

Routes that render the components between NavBar and Footer:

* /
   - MainPage

* /login
   - SessionForm
* /signup
   - SessionForm

* /users/:userId
   - ProfileComponent
   - PropertyIndex

* /properties/:propertyId
   - PropertyShow
* /properties/new
   - PropertyForm
* /properties/:propertyId/edit
   - PropertyForm

* /images/:imageId
   - ImageShow
* /images/new
   - ImageForm
* /images/:imageId/edit
   - ImageForm

* /bookings/:bookingId
   - BookingShow
* /bookings/new
   - BookingForm
* /bookings/:bookingId/edit
   - BookingForm

* /transactions/:transactionId
   - TransactionShow
* /transactions/new
   - TransactionForm
* /transactions/:transactionId/edit
   - TransactionForm

* /PropertyReviews/:propertyId/new
   - PropertyReviewForm
* /PropertyReviews/:propertyId/edit
   - PropertyReviewForm
