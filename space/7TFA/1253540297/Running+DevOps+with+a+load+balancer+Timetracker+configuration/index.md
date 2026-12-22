# Running DevOps with a load balancer Timetracker configuration

Timetracker is not designed for load balancing, so installing Timetracker in a load-balanced DevOps environment is not officially supported.

However, we have seen the following configuration of Timetracker to work within a load-balanced environment.

## Install Timetracker

Timetracker must be installed and running only on one server in your environment. Running multiple instances of Timetracker services will cause issues.

## Configuration Tool: Recommended configuration

Set the Timetracker Configuration Tool DevOps Server URL field to an actual DevOps server URL, preferably the one where Timetracker is installed and not to have the load balancer URL set in that field:

Image — asset pipeline pending  
FAQ\_Running\_DevOps.png

## Service Account: Recommended configuration

Set up a default application pool identity in IIS for Timetracker which will then act as the Service Account:

Image — asset pipeline pending  
AQ\_Running\_DevOps\_Service\_Acc.png

This is the configuration we have seen will work as was confirmed by several of our customers. However, please note that there is a possibility that even this will not work for you, since load balancer is not officially supported by 7pace Timetracker.