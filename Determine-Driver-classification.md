## Driver classification 

_**All examples can be found in the postman files within the code base.**_

All variables within the OpenFisca library are case sensitive (lower case only) and defined with default values so only variables where the default value is to be modified are required, although all variables (except where a calculation is required) can be set if so desired. 

### Summary
The Driver classification is a pre-step to determining the work hours for an employee.  If there are doubts about which category of work the Work hours should be classified the driver classification can help to clarify based on the rules defined in the MVOHWR.

### Example
The following example shows all variables related to driver classification.  Code indentation is preserved in edit mode for this page.

```
    {
        “persons”: --> This the root of the OpenFisca JSON structure and is mandatory for all OpenFisca requests
         {
             “HMVO”: ---> This Tag can be named anything but represents an individual --  There can be many individuals in one request. 
             {
                 -- The following variables are used for the driver classification
                 “mvo__vehicle_is_operated_by_employee”: {“2020-09-25": false}, 
                 “mvo__vehicle_is_designed_for_rails”: {“2020-09-25": false},  
                 “mvo__vehicle_is_powered_by_muscles”: {“2020-09-25": false},
                 “mvo__operates_a_bus”: {“2020-09-25": false},
                 “mvo__has_collective_cmvo_agreement”: {“2020-09-25": false},
                 “mvo__is_cmvo_under_prevailing_industry_practice”: {“2020-09-25": false},
                 “mvo__distance_from_home_terminal”: {“2020-09-25": 12},
                 -- The Null variables are used to calculate results and to determine the driver's classification
                 “mvo__is_bus_operator”: {“2020-09-25": null},
                 “mvo__is_hmvo”: {“2020-09-25": null},
                 “mvo__is_cmvo”: {“2020-09-25": null},
                 “mvo__is_other”: {“2020-09-25": null}
             }
        }
    }
```
