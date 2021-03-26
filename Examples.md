# Sample Requests
All variables within the OpenFisca library are case sensitive (lower case only) and defined with default values so only variables where the default value is to be modified are required, although all variables (except where a calculation is required) can be set if so desired.

<b>Note:</b> All of the OT calculations for the MVOHWR are 2 step processes and require summed fields to be added to the second request.  Details explained below.  

## Covered by the MVOHWR
### Summary
The Employer's or Employee's wanting to know whether or not these regulations apply to their situation.  If there are doubts about whether or not your situation is covered under the MVOHWR, the Covered by MVOHWR can help clarify based on the rules defined in the MVOHWR.

### example

## Driver classification 
### Summary
The Driver classification is a pre-step to determining the work hours for an employee.  If there are doubts about which category of work the Work hours should be classified the driver classification can help to clarify based on the rules defined in the MVOHWR.

### Example
The following example shows all variables related to driver classification.  Code indentation is preserved in edit mode for this page.

`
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
`

## Calculate OT - Single employment situation
### Summary
This example represents a City motor vehicle operator schedule and shows how to use the library to calculate the daily over time owed, this does <b>not</b> represent the final outcome of the Overtime Owed to a client according to the MVOHWR.  Each day represented in the weekly schedule need to be summer and provide into the step 2 of the calculation.   
  
### Example
The following example shows a sample request for a CMVO.  

Possible work schedule variables are 
- “daily_work_schedule__total_hours_city_operator”  -->  All daily worked hours for which the driver was a City Motor Vehicle Operator 
- “daily_work_schedule__total_hours_highway_operator” --> All daily worked hours for which the driver was a Highway Motor Vehicle Operator 
- “daily_work_schedule__total_hours_bus_operator” --> All daily worked hours for which the driver was a Bus Operator 
- “daily_work_schedule__total_hours_other”  --> All daily worked hours for which the Employee of the federally regulated enterprise where engaged in work other than a Motor Vehicle Operator i.e. Warehouse worker, Office staff, etc. 

<b>Part 1</b> - Calculate daily OT
{
    “persons”: --> This the root of the OpenFisca JSON structure and is mandatory for all OpenFisca requests
    {
        “monday”: ---> This Tag can be named anything but represents the work schedule for one day --  We recommend naming each for the day but it is not required.  
        {
            -- Client's daily hours worked
            “daily_work_schedule__total_hours_city_operator”: {“2020-09-25": 10},
            -- This variable will return the results of the daily OT owing.
            “calculate_overtime_daily__overtime_worked_hours”: {“2020-09-25": null}
        },
        “tuesday”:
        {
            “daily_work_schedule__total_hours_city_operator”: {“2020-09-25”: 10},
            “calculate_overtime_daily__overtime_worked_hours”: {“2020-09-25”: null}
        },
        “wednesday”:
        {
            “daily_work_schedule__total_hours_city_operator”: {“2020-09-25": 10},
            “calculate_overtime_daily__overtime_worked_hours”: {“2020-09-25": null}
        },
        “thursday”:
        {
            “daily_work_schedule__total_hours_city_operator”: {“2020-09-25”: 10},
            “calculate_overtime_daily__overtime_worked_hours”: {“2020-09-25”: null}
        },
        “friday”:
        {
            “daily_work_schedule__total_hours_city_operator”: {“2020-09-25": 10},
            “calculate_overtime_daily__overtime_worked_hours”: {“2020-09-25": null}
        },
        “saturday”:
        {
            “daily_work_schedule__total_hours_city_operator”: {“2020-09-25”: 0},
            “calculate_overtime_daily__overtime_worked_hours”: {“2020-09-25”: null}
        }
    }
}

<b>Part 2</b> - Calculate weekly OT 
{
    “persons”:  --> This the root of the OpenFisca JSON structure and is mandatory for all OpenFisca requests
    {
        “calculate_OT”: ---> This Tag can be named anything but represents the weekly work schedule for one individual  
        {
            “weekly_work_schedule__total_hours_city_operator”: {“2020-09-25": 50}, --> This value represents the total non-holiday hours worked in the week.
            “calculate_overtime_daily__overtime_worked_hours”: {“2020-09-25": 5}, --> The sum of all the daily overtime must be entered for CMVO, BMVO and Other (Optional  for HMVO)
            “calculate_overtime__overtime_worked_hours”: {“2020-09-25": null} --> Total weekly Overtime owed to the individual
        }
    }
}


## Calculate OT - Mixed Employment - Non averaging



## Calculate OT - Mixed Employment - Averaging Scheme