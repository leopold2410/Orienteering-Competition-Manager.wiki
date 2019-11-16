# Requirements for orienteering event tool
## Organizational
### Issues
* [#2](../issues/2)

## Preliminary Design Criterias

1. Reliability: One must be able to rely on the fact that the data are processed correctly according to the implemented rules
1. Multi-user capable: The tool must enable the processing of several users at the same time. Warning while processing the same data.
1. Scalability: It must also be suitable for major events and still provide a reliable response time
1. Interoperability: Interfaces to other systems must be easy to integrate
1. Usability: e.g. no questions with every input
1. Offline Capability: no dependencies on remote services, so competitions can take place in remote areas

## Features
### Manage Competitors
Management of competitors include: 
* manage basic data (add, remove, edit, import clubs basic data)
* optional assignment to a club
  * manage clubs (add, remove, edit, import clubs basic data)
* compulsory assignment to a country
  * management countries
* optional assignment to region/state
  * management of regions/states
* optional assignment to sports associations
  * for evaluating championships
* optional assignment of different rank points (for start list creation, check team rules, ...) 
* management of identification (e.g. chip- or bib number)
* management of teams (e.g. for relay or team competitions)
  * crud and check team rules 

### Management of Competitions
* manage basic competition data (add, remove, edit, import basic data)
* support different types of competitions: single, team, relay, score
  * multi-day or stages mode
* entries
  * automatic categorization of entries based on deadlines (late entries)
* classes (special case: age classes)
* routes and control points
* start times
  * optimization based on ruleset
  * define time ranges for some competitors (requests to start early or late)
* payment and bills
  * bill printing
  * ? support online payment
* bookings of additional things
  * SI card
  * accomodation (hardfloor, camping, ...)
  * food offer (breakfast, dinner, ...)


### Operational Tasks during Competitions
* reading in data of competitors
  * support SI-Cards
* checking if competitor successfully completed the course (e.g. by a flexible dynamic rule set)
* supervise execution
  * dynamically configure alarms on controls when there is a striking accumulation of mispunshes
  * automatic warning when competitor is over max. expected time
  * disqualification of competitors 
* support speaker
  * support of radio controls
* editing courses
  * stolen/not working/wrongly positioned controls
  * graphical editing ofvroutes and control points
  * automatic recalculation of results
* results
  * produce different results (e.g. separate championships, open category)
  * support different modes of resulting time or point calculation, split times
  * printouts of results
    * support of bon printers
    * managing templates
  * deployment of web results
    * support for live results
  * displaying live results
* analysis of missing competitors
* analysis of unlikely results/split times

### Import/Export
* read/write IOF Data Standard <https://github.com/international-orienteering-federation/datastandard-v3> files 
* import of different rank points of competitors (Germany: Bundesrangliste)
