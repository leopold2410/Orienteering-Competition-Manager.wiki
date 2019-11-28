## First Big-Picture Draft:
![](https://github.com/leopold2410/Orienteering-Competition-Manager/blob/InitialDatamodel/doc/Classdiagram.jpg)
## Basic Data
![](https://github.com/leopold2410/Orienteering-Competition-Manager/blob/InitialDatamodel/doc/BasicData.jpg)

* Address: Address of Organizations or Persons
* Country with 2, 3 digit or numeric identifier according to ISO3166
* Currency with code according to ISO4217
* Amount amount of money in a currency, fixed point representation with long value and precision

## Competitor and Organizations
![](https://github.com/leopold2410/Orienteering-Competition-Manager/blob/InitialDatamodel/doc/CompetitorAndOrganizations.jpg)

* A Person may be any person living in our universe, which would like to attend an orienteering event. A person is identified by name and surename, if not sufficient the address might bei used as additional criteria.
* A Competitor is a specialization of Person. A competitor may take part in an race. An Competitor might be member of one  or multiple organizations.
* An organization might be a part of another organization. The Organization is identified by name. 
* The OrgamizationType is identified by name and might be national association, regional association, etc.
* There are different rankings (e.g.: IOF, BRL, Parktour). Each Ranking has its own RankingClasses. The Competitor earns ranking points through races, where he/she starts in a specific race class. This race class might differ to the ranking class but there must be an compatibility matching to the ranking class.
* A Competitor has some ControlCards assigned. A ControlCard is a system capable of time tracking and tracking of control points along the course 

## Event
![](https://github.com/leopold2410/Orienteering-Competition-Manager/blob/InitialDatamodel/doc/Event.jpg)

* The Event is the central entity, it might provide multiple stages (Races) and eventservices. 
* Fee: Fees are an amount of money which must be paid to consume services or for entry. The Event provides the fee definitions (different fee levels according to a registry deadline) 
* Race: An Event might provide one to multiple Races. A Race might provide additional Services (e.g.: rental of control cards) 
* Service: An Event provides Services for participants. Services are identified by name and might be accomodation or additional activities. A Service provides Fees for booking this service
* EventEntry: A person can register to an Event in form of an EventEntry
* EventServiceBooking:  for an EventEntry additional services might be booked (more on this topic you will find in the section Fees and Billing)

Designed with [Umlet](https://www.umlet.com/)