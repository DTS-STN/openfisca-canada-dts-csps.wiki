# Overview of project

The goal of this project was to bring together a multiple disciplinary team for a 3 week engagement to develop a Legislation as Code solution for the Motor Vehicle Hours of work regulations (MVOHWR) and to build a Policy Difference Engine that could be used to run comparisons of current regulations against proposed changes to provide concrete examples of the impact of the policy change.

The MVOHWR defines specific regulations for compensation required for extra work for any employee who's employer is federally regulated and engaged in the transport of goods, passengers and/or mail by motor vehicle.  

## What this project is not
This application follows a modular approach to system design and as such this library is not an end user centric system.  This library is a component of an application that provides a JSON based Rest API of the MVOHWR that can be leveraged by various systems to provide consistent results related to the calculation of overtime for any employee's regulated by MVOHWR.  

This library provides a specific implementation of the rules as they relate to the MVOHWR.  This system does not persist any information.

## Rules as Code
For more information of Rules as Code, check out the following links:
* [Rules as Code- Part 1](https://www.youtube.com/watch?v=uaFcM-jQxaM) - Offered by Canada School of Public Service
* [Rules as Code- Part 2](https://www.youtube.com/watch?v=6qS31pHvwKE) - Offered by Canada School of Public Service
* [Emerging Technology Guide: Rules as Code](https://www.digital.nsw.gov.au/digital-transformation/policy-lab/rules-code) - Offered by New South Wales Government

## Approach followed- Better rules

Legislation as Code is still a relatively new concept but has been steadily gaining interest globally over the last few years.  For this engagement, we leveraged Better rules approach developed in Australia and New Zealand to help facilitate the integration of the different domains and to help in the analysis of the MVOHWR. 

Note: For this specific engagement we took an iterative approach, breaking down smaller pieces of the regulations and developing the Rules as Code library before moving on to the next piece.  Due to the complexity of this regulation, We found the iterative approach allowed the team to focus on particular aspects of the regulations as the details of the calculation get lost with time.

For details on the Better Rules approach see [The Practical Better Rules Workshop Manual](https://betterrules.nz/workshop-manual.html)

## Participants involved
This engagement included participants from: 
* ESDC Labour program - Policy and Legal experts
* Department of Justice - Legal experts
* Canada School of Public Service - Facilitation and Process documentation
* ESDC - Digital and Client Data Team - Rules as Code Expert
* ESDC - DTS Development Team - Legislation as Code developers
* ESDC - Code for Canada (Team Babel) - (Product Manager, Designer and Developer) 
 
# Motor Vehicle Operator Hours of Work regulation (MVOHWR)
   The MVOHWR is enabled under part III of the Canada Labour Code and defines specific regulations respecting hours of work standards for employees engaged in the transport of goods, passengers and/or mail by motor vehicle for any federally regulated employers.

For details of the regulations or related Legislation:
* [Motor Vehicle Operators Hours of Work Regulations](https://laws-lois.justice.gc.ca/eng/regulations/C.R.C.,_c._990/index.html) 
* [Canada Labour Code - Part III](https://laws-lois.justice.gc.ca/eng/acts/L-2/page-36.html#docCont)
* [Commercial Vehicle Drivers Hours of Service Regulations](https://laws-lois.justice.gc.ca/eng/regulations/SOR-2005-313/)

# Technical Details
   The MVOHWR rules have been implementation using Python and the OpenFisca Framework, developed by the Government of France.
   
This library is currently being hosted by ESDC : [Click here to access the API](https://openfiscacanada-dts-csps-main.dev.dts-stn.com) 

## What is OpenFisca?

OpenFisca is an open source platform to write rules as code.  OpenFisca enables policy maker's to describe a specific piece of legislation and provides a rest API interface to represent the rules described in the legislation.  This allows users to simulate situations as input (i.e Motor Vehicle Operator work schedules), ask for a calculation as output (i.e. Total OT hours) to get your results.

For more information check out the [Official OpenFisca Site](https://fr.openfisca.org/).

# Related projects

* Policy Difference Engine - The policy different engine leverages this project to provide a user friendly interface for Legislator's and Policy maker's to enter work schedules and simulate changes to the existing legislation to determine the impact of the change on the specific client.   

- GitHub Repos: [MVOHWR - Policy Difference Engine](https://github.com/DTS-STN/policy-dev-eng-dts-csps) 
- To access the Policy difference Engine [click here](https://policy-diff-main.dev.dts-stn.com/)
   

# Things you should know to use the library
1. The MVOHWR can be used to calculate OT for employees associated with a federally regulated enterprise engaged in the transport of goods, passengers and/or mail by motor vehicle.  
2. Any hours worked on a designated Holiday are not regulated by the MVOHWR and therefore will not be included in the output of any calculation using the MVOHWR API.  
3. In the event that there is a tie for the number of hours worked for a given time period, The standard hours worked for that period will be determined in the follow Hierarchy; Canada Labour code > City Motor vehicle Operator > Highway Motor Vehicle Operator
4. Total Hours for weekly calculations should **not** include hours worked on a designated holiday.

# How to use the Library 
The following are sample requests and do not represent the full capabilities of the MVOHWR API.  All variables with the library are documented to provide information on their usage and links to the referenced legislation.  Explore the MVOHWR variable library through the OpenAPI specification [located here](https://openfiscacanada-dts-csps-main.dev.dts-stn.com/spec). 

Note: The OpenAPI specification is not end user friendly and is intended for developers.  For T 

# Testing
 - Unit testing - THE MVOHWR code base includes unit testing for all of the variables within the library.  See the project make file for details on running the test suite.
 - Postman Tests - Included in the code base is a suite of integration tests developed in Postman that can be used as a reference for how to interact with the MVOHWR Rules implementation.  The Postman test provides an extensive suite of examples.

For more details on Postman, [visit their official site](https://www.postman.com/)   

## Examples

 - Driver classification - 

 - Calculate OT - Non averaging 
    - Non mixed employment
    - mixed employment
 - Calculate OT - Averaging Scheme 


