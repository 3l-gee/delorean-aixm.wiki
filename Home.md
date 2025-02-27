```
 ██████╗  ███████╗ ██╗       ██████╗  ██████╗  ███████╗  █████╗  ███╗   ██╗ 
 ██╔══██╗ ██╔════╝ ██║      ██╔═══██╗ ██╔══██╗ ██╔════╝ ██╔══██╗ ████╗  ██║ 
 ██║  ██║ █████╗   ██║      ██║   ██║ ██████╔╝ █████╗   ███████║ ██╔██╗ ██║ 
 ██║  ██║ ██╔══╝   ██║      ██║   ██║ ██╔══██╗ ██╔══╝   ██╔══██║ ██║╚██╗██║ 
 ██████╔╝ ███████╗ ███████╗ ╚██████╔╝ ██║  ██║ ███████╗ ██║  ██║ ██║ ╚████║ 
 ╚═════╝  ╚══════╝ ╚══════╝  ╚═════╝  ╚═╝  ╚═╝ ╚══════╝ ╚═╝  ╚═╝ ╚═╝  ╚═══╝ 
```
# Introduction
The world of aeronautical data management is in transition from paper to digital products. This transition is supported by a standard, the Aeronautical Information Exchange Model (AIXM). While this standard provides guidance on how data should be stored and exchanged, the actual creation, manipulation or visualisation of such data is a challenge. 

While a range of commercial products offer based on AIXM exists, Delorean aims to fill a gap - providing an open source alternative to such tools. Delorean itself doesn't provide a way to edit or view the AIXM dataset, but it does allow a seamless transition between XML and PostgreSQL and vise versa by generating the necessary schema, tables, and loading / extracting the data to and from the tables. Turning your PostgreSQL into a Aeronautical Database that can handel any features found in aixm. _In the future We can expect views and stored procedures to be initialised as well, which would make data generation and visualisation much easier. This is particularly important for features that follow the timeslice data structure._ Currently, a limited number of views have been created to cover some common use cases of aixm (vertical structure, airport, navaid). 

# Usage

All interaction are all made through the command-line interface (cli). 

## Start
To start using the application, you can run the following command:
```bash
# Normal startup
java -jar delorean.jar

# Debuging mode (Verbose)
java -jar delorean.jar -v
```

## Contaniner
Now we want to open a container, each container can be seen as folder that has it own id, schema and dataset. The id is used as a unique identifier when referencing the container. The schema defines the schema data structure to be used. Possible options are 

- a5_1 - ([AIXM 5.1](https://aixm.aero/page/aixm-51-511))
- a5_1_1 - ([AIXM 5.1.1](https://aixm.aero/page/aixm-51-511))

This will affect the type of data that can be loaded into the container, as well as the validation rules for the schema and the dataset. The dataset itself can only be loaded by other functions
```bash
> new a5_1
[INFO] New container: 35591d
```

## Database Configuration

To connect our container to a database we first have to define with wich version we want to work with:

- a5_1 - ([AIXM 5.1](https://aixm.aero/page/aixm-51-511))
- a5_1_1 - ([AIXM 5.1.1](https://aixm.aero/page/aixm-51-511))

Then we have to give additional information to define a connection with url, username, password and the hbm2ddl. 
```bash
> db_config - a5_1
Feb 27, 2025 11:14:59 PM org.hibernate.Version logVersion
INFO: HHH000412: Hibernate ORM core version [WORKING]
Enter URL, [url:port/database] :                  # exemple : localhost:5432/delorean
Enter username :                                  # exemple : postgres
Enter password :                                  # exemple : postgres
Enter hbm2ddl, [create, update, validate, none] : # exemple : none
```
HBM2DDL stands for Hibernate Mapping to Data Definition Language. The hbm2ddl tool is used to automatically generate or update database schemas based on Hibernate entity mappings.

- create – Drops existing tables and creates new ones each time the application starts.
- update – Updates the existing schema without deleting data.
- validate – Verifies that the database schema matches the entity mappings but does not modify it.
- none – Disables automatic schema generation.

## XML Configuration

# Development Guide

# Architecture & Design

# Support & Community

# FAQ
