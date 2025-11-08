# System Architecture for Refreshi

## Frontend
- Mobile app built with React Native.
- Map integration showing store locations.
- User sign-up with Google and Email authentication.
- UI features: swipe, tap, onboarding screen.

## Backend
- Node.js server handling API requests.
- User and business authentication.
- Order management and notifications.
- Delivery and collection logic.

## Database
- MongoDB to store users, businesses, products, orders, and notifications data.

## Communication
- Frontend communicates with backend via REST APIs.
- Backend interacts with database for data storage and retrieval.
- Push notification service connects to mobile app.

## Technical Feasibility
- React Native supports cross-platform mobile development.
- Node.js handles asynchronous requests efficiently.
- MongoDB provides flexible document-based storage.
- Google authentication simplifies user sign-up.

## Wireframe and User Flow

### Wireframe Sketch

Below is a simple wireframe layout of the Refreshi app showing the main screens:

- Home screen with interactive map and store pins.
- Surprise bag categories selection.
- Order confirmation and delivery/collection options.
- User sign-up and onboarding.
- Business dashboard for inventory management.


### User Flow Diagram

The user flow for Refreshi is as follows:

1. Open app → Onboarding and sign-up.
2. View nearby stores on map.
3. Select category (deli, bakery, vegetables).
4. Choose surprise bag and delivery method.
5. Place order and track status.
6. Receive notifications for deals.
7. Businesses update their inventory via dashboard.

Simple Userflow for Refreshi Sign-up

Start
  |
  v
[Open App]
  |
  v
[Onboarding: Sign up/Login]
  |
  v
[Home Screen: Map & Nearby Stores]
  |
  v
[Select Category: Deli/Bakery/Vegetables]
  |
  v
[Choose Surprise Bag]
  |
  v
[Select Delivery or Collection]
  |
  v
[Place Order]
  |
  v
[Order Confirmation]
  |
  v
[Receive Notifications on Deals]
  |
  v
[Stores Manage Inventory on Dashboard]
  |
  End
 

