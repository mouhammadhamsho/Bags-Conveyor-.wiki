# System Requirement -------->   Acceptance Testing
# System Design      -------->   System Testing
# Architecture Design-------->   Integration Testing
# Module Design      -------->   Unit Testing
# Coding


---------------------
## Purpose:
-----------------
### ### The purpose of this system is to install a conveying system in the airpot. These conveyor systems are to move different
### ### types of luggages to the awaiting passengers.
### ### The system should consist of 3 conveyors as follows:
### ### Conveyor 1 : is the first linking conveyor between the baggage loaderr personel 
### ### Conveyor 2 : is a buffer conveyor 
### ### Conveyor 3 : is the main conveyor
----------------------------------
Functionality:
----------------------
Bags should be loaded by Conveyor 1.
Bags should be conveyed to conveyor 2 through conveyor 1
Bags should be moved from conveyor 2 to conveyor 3 and keep cycling till the bag is picked
The conveyors 1 and 2 should be bidirectional
Conveyor 3 is one directional
--------------------------------------
Timing functionality:
One cycle should be completed in max 90 seconds
------------------------------------------------
Safety functionaliyy
A whole system Emeregency stop should be supported
1. near the operator
2. In the field
Every conveyor should be prtocoted against stuck conditions 
-----------------------------------------------
Control panels:
------------------------------------
Control panel should contain 
System Start
System Stop
Emergency Stop
Conveyor n start buttons
Conveyor n stop button
Conbeyor 1 Running status
Conveyor n Fault
Conveyorn 1 emergency stop
-----------------------------------
:
The system should prevent bags clahshing
Safety:
User should be able to press emergency button when any problem occurs

--------------------------
Security:
All system should have the ability for a master lockdown from the contorl room
Opening any control panel for electricla reqwinrg should be controlled by an Electrical Key
-----------------------------------------------------
