# Project Description

This project is about examining COVID-19 related posts to examine the public response to interventions.

# Technical Requirements

* Python environment in order to develop project
    * Python version shoul be greater than 3.5
* Database platform in order to store and analyze data
    * PostgreSQL should be used and installed 
* Load balancers will be used in order to manage user traffic
    * Tengine or Nginx

# Questions

1. What will the platforms for the service ?(eg. mobile,web,mobileweb)
2. Is there any performance considerations ? 
    2.1 For example, users have to see their result maximum of 2 seconds.
3. Is there any availability considerations ?
4. What will be analysis types ?
5. How do we visualize data ? Can user select a graph type ? 


# Requirements

## Functional Requirements

* The system accepts only authorized users
* The system display a general homepage about stats
    * Total tweets about covid-19
    * Total tweets about covid-19 (man)
    * Total tweets about covid-19 (woman)
    * Total tweets about covid-19 (age between x-y)
* The system is able to query covid-19 related posts according to the criteria

## Non-Functional Requirements

* The system will convert raw data into graphs
* The system will store login credentials in database
    * The database will use security features(PsotgreSQL security)
* The system segments data according to the country,gender and age

## Performance Requirements

* The system will throw timeout in 5 seconds in case of failure in login operation
* The system will throw a timeout in 10 seconds in case of search functions

# Scenarios

* The user will login the system via its credentials
* The user will see a general statistics page about the project
* The user will query the data according to the criteria
* The system will refresh the statistics every 1 hour

# Limitations

* The user can search maximum of 100 result in each search requests
* The default stats always show last 7 days