## Welcome to the Census-Management-System wiki!
This library is a wrapper around UN's world population's database in year 2015.
With this service you can do the following:
-view a chart of population in a specific year from a specific country, and get a pdf output from it. (/chart/year/country)
-update population database(/updateinformation)
-make a country information protected(/protectedcountry)
-get population in a specific year from a specific country(/getyearc/year/country)
-get a sorted list of countries based on a specific variant in a specific year(/proplist)
-get a sorted list of countries based on population in a specific year(/population_list)
-get a list of countries with negative population growth(/negative).

this library is written in python on django framework. first run the standard procedure in django framework to create database tables.
after creating database tables, you are good to go and run the code. for this you need a server. Django default server is enough for local use.