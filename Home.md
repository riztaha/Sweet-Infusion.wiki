# Option 10: Food Pick-up Ordering
A food ordering experience for a single restaurant. Hungry clients of this fictitious restaurant can visit its website, 1)**select one or more dishes** and 2)**place an order for pick-up**. They will 3)**receive a notification when their order is ready**.
The restaurant and client both need to be notified since this app serves as an intermediary.
When an order is placed the 4)**restaurant receives the order via SMS**. The restaurant can then 5)**specify how long it will take to fulfill it**. Once they provide this information, the 6)**website updates for the client and also notifies them via SMS**.
You can use a modern telecomm API service such as Twilio to implement SMS communication from the website to the client and restaurant.
For inspiration check out how Ritual works, but keep in mind that's implemented as a native app and serves more than one restaurant.

## Stack Requirements
Your projects must use:
* ES6 for server-side (NodeJS) code
* NodeJS
* Express
* RESTful routes
* One or more CSS or UI "framework"s:
* jQuery
* A CSS preprocessor such as SASS, Stylus, or PostCSS for styling -- or CSS Custom properties and no CSS preprocessor
* PostgreSQL and pg (with promises) for DBMS
* git for version control
 
-----------------------------------------------------------------------------------------------------
## User Story

As a customer, I want to-----, because——
See location of DESSERT restaurant
* 1) Pick the choice of food/drink 
* 2) Go to the order page and (enter their cellphone number, placing the order)
* 3) Send order details to user’s email/text
* 3+6) Client receives order status when it is ready (via SMS)
* Nice to have - Make a payment
* Nice to have - Track the order 
* Nice to have - Remind user via SMS when to leave their house to pick up the order in time (choose if they are walking, biking, driving to see estimated time to arrive at location) 
* Nice to have - user login 
* Nice to have - adding favourite food/ save for later 


As a restaurant, I want to ———, because ———
* 4) Receive notification of pending order - See when order is placed
* 5) Be able to give an estimated time of when food will be ready
* Nice to have - Accept payment
* Nice to have - Login to edit the menu/prices
* Nice to have - Create a menu
* Nice to have - Edit / Delete the menu
* Nice to have - Royalty program for repeat customers

-----------------------------------------------------------------------------------------------------
ERD - https://www.lucidchart.com/documents/edit/6ec15ef3-b3b4-4690-99f3-e2c6623ce9a6/0_0?shared=true
-----------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------
## ROUTES -
Pages:
	Three for the customer:
	Index, Menu, cart, 

	Two for restaurant:
	Edit/delete menu items, orders in place

Index: GET
Menu: GET, POST (to cart)
Cart: GET & POST, DELETE, PUT

Menu-Edit: GET, POST, PUT, DELETE
Current-Orders: GET, POST

## COOKIES!!
(N.T.H) PASSWORDS!!

-----------------------------------------------------------------------------------------------------
## WIRE FRAME -
