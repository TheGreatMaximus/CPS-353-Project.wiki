API: Google maps, Google places, Google calendar

Description:  This project is a website that will allow people without transportation to get a ride from another person to a specific destination. The users of this site are intended to be Gordon College students. The objective of this project is provide a platform that Gordon students without a car can use to get a ride to somewhere off campus that the shuttle doesn’t go. The shuttle is not able to transport everyone without a vehicle to the places they wish to go. This site intends to fix that problem by giving a platform for people who need rides and matching them up with people willing to give rides. By having such a platform it is necessary to have a system that will allow users to see what experience a passenger or driver will provide. Therefore users will be able to report their experience with a driver/passenger and post this review on their profile to ensure that people giving/receiving rides are accommodating to one another. Drivers will be able to create a ride and passengers will be able to request or join a ride. A passenger will also be able to follow a driver after a ride if they provide rides to locations they often will visit. A driver will be able to post frequent routes on their own page, the vehicle that they use, contact information and read location reviews. A passenger will have a page as well to post contact information, read location reviews, ride preferences, see followed driver’s currently scheduled rides and destinations that are currently very highly traveled to. An anonymous user would only be able to see highly traveled locations, current rides in a limited capacity censoring the name of the driver/other passengers and being able to view most recent reviews on destinations traveled by other users.


Problem Statement: Students without access to a car on campus lack the ability to get flexible transportation to locations off campus.

Solution: My website will solve this problem by allowing students who have cars to provide rides to students without cars who also desire to go to the same location.  

## ## Domain Objects

### ### Destination: 

A location that passengers would like to get to

Relations: Ride has a Destination, Destination has reviews
		
### ### Ride: 

Distance traveled between two destinations that is scheduled to happen at a specific date, with both a
driver and passenger/passengers. A ride can also be two way, with additional information such as pickup time being required.

Relations: Ride travels to a destination, Ride has reviews
		
### ### Review: 

A review out of 5 to report how the last ride was

Relations: Review is a part of the overall transaction of a ride, a review can be left on a destination

## ## Human Users

### ### Driver:

A user with a car looking to provide rides to potential passengers

Goals: Obtain extra spend money by providing rides, provide easier event carpooling, Get in contact with people interested in going to certain events

Human Relations: Driver can provide a ride to a passenger, Driver can rate a passenger

Domain Relations: Driver creates a ride for a passenger to join, a driver creates a review to rate the passenger
		
### ### Passengers:

A user without a car looking to request/join rides of drivers

Goals: Get a ride to a Destination, Find a reliable driver with good reviews and see potential destinations to travel to.

Human Relations: Passengers get a ride from a Driver, Passenger can rate Driver

Domain Relations: Passenger creates a review to rate a Driver, Passenger requests/joins a ride provided by a driver

### ### Anonymous: 

A passenger that is not logged into the website with limited access and only able to view currently available rides and most traveled to locations.

Goals: Look at available rides, see reviews on potential destination, see reviews on potential drivers

Human Relations:Anonymous views driver’s reviews,  Anonymous views destination’s reviews

Domain Relations:Anonymous uses the review to view both a destination’s reviews and a driver’s reviews
