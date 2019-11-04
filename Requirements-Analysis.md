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
1. Offline Capability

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
* management of identification (e.g. chip- or bib number)
* management of teams (e.g. for relay or team competitions)

### Management of Competitions
* manage basic competition data (add, remove, edit, import basic data)
* classes (special case: age classes)
* routes and control points
* start times
* payment and bills

### Operational Tasks in Competitions
* reading in data of competitors
* checking if competitor successfully completed the course (e.g. by a flexible dynamic rule set)
* supervise execution
* support speaker
* editing courses
* results
  * produce diffenernt results (e.g. seperate championships, open category)
  * printouts of results
    * support of bon printers
    * managing templates
  * deployment of web results
    * support for live results
* analysis of missing competitors

