# Sample Requests

_**All examples in this documented can be found in the postman files within the code base.**_

All variables within the OpenFisca library are case sensitive (lower case only) and defined with default values so only variables where the default value is to be modified are required, although all variables (except where a calculation is required) can be set if so desired.

**Note:** All of the OT calculations for the MVOHWR are 2 step processes and require summed fields to be added to the second request.  Details explained below.  

## Covered by the MVOHWR
### Summary
The Employer's or Employee's wanting to know whether or not these regulations apply to their situation.  If there are doubts about whether or not your situation is covered under the MVOHWR, the Covered by MVOHWR can help clarify based on the rules defined in the MVOHWR.

### Example
The following example shows all variables related to determining is the employee is covered by the MVOHWR.  Code indentation is preserved in edit mode for this page.

```
{
    "persons":  --> This the root of the OpenFisca JSON structure and is mandatory for all OpenFisca requests
    {
        "Person":  ---> This Tag can be named anything but represents an individual --  There can be many individuals in one request.
        {
            -- Input data for determining if the employee is covered by the MVOHWR
            "does_transport_goods_or_passangers_by_motor_vehicle": {"2020-09-25": false},
            "does_transport_mail_in_canada": {"2020-09-25": false},
            "falls_under_part_three_of_clc": {"2020-09-25": true},
            "is_there_an_employment_relationship": {"2020-09-25": true},
            -- This variable indicates if the employee is covered by the MVOHWR
            "is_covered_by_mvohwr": {"2020-09-25": null}
        }
    }
}
```
## Driver classification 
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

## Calculate OT - Single employment case
### Summary
This example represents a City motor vehicle operator schedule and shows the 2 step process to calculate the overtime owed to the employee.  Step 1 of the process is to calculate the daily overtime owed to the employee. The total daily overtime must be summed for each day in the period to be provided into Step 2 of the calculation.  Step 2 calculates the total weekly overtime owed and represent the final outcome of the overtime owed to a client according to the MVOHWR.  

The mixed employment case (i.e. Client that has hours worked in more than one driver classification for the period being calculated) follows the exact same process as the single employment case.  
 
### Example
The following example shows a sample request for a CMVO.  

Possible work schedule variables are 
- “daily_work_schedule__total_hours_city_operator”  -->  All daily worked hours for which the driver was a City Motor Vehicle Operator 
- “daily_work_schedule__total_hours_highway_operator” --> All daily worked hours for which the driver was a Highway Motor Vehicle Operator 
- “daily_work_schedule__total_hours_bus_operator” --> All daily worked hours for which the driver was a Bus Operator 
- “daily_work_schedule__total_hours_other”  --> All daily worked hours for which the Employee of the federally regulated enterprise where engaged in work other than a Motor Vehicle Operator i.e. Warehouse worker, Office staff, etc. 

**Important Note:** Weekly hours do **not** include hours worked on a designated holiday however it is important to identify that there was a holiday in the period by setting the "weekly_work_schedule__total_holiday_days_in_period" variable.   

<b>Part 1</b> - Calculate daily OT - Code indentation is preserved in edit mode for this page.

```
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
```

<b>Part 2</b> - Calculate weekly OT - Code indentation is preserved in edit mode for this page.

```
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
```

## Calculate OT - Mixed Employment - Averaging Scheme
### Summary
This example represents a mixed employment schedule with an averaging scheme over 1 month.  This is a 2 step process to calculate the overtime owed for the period.  Step 1 is to calculate the Overtime for all weeks, only weeks where the majority of the hours worked were Other or Bus are impacted by the averaging scheme, the number of weeks and total of all the other and bus weekly are required for step 2 of the averaging calculation.  All weeks remaining weeks for CMVO and HMVO should be totalled together for Step 2.  The calculated value from Step 2 represents the final outcome for overtime owed to a employee according to the MVOHWR.  

**Important Note:** Weekly hours do **not** include hours worked on a designated holiday however it is important to identify that there was a holiday in the period by setting the "weekly_work_schedule__total_holiday_days_in_period" variable.   
 
### Example
The following example shows a sample request for a CMVO. - Code indentation is preserved in edit mode for this page.
 
```
{
    “persons”:  --> This the root of the OpenFisca JSON structure and is mandatory for all OpenFisca requests
    {  
        “week_1": ---> This Tag can be named anything but represents the weekly work schedule for one individual. 
        { 
            --  Enter all non-holiday hours worked for the week
            “weekly_work_schedule__total_hours_highway_operator”: {“2020-09-25": 33},
            “weekly_work_schedule__total_hours_other”: {“2020-09-25": 19},
            -- This variable calculates the overtime for the week.
            “calculate_overtime__overtime_worked_hours”: {“2020-09-25": null},
            -- This variable determines which category of work for which this overtime is owed.
            “work_category_majority_type”: {“2020-09-25": null}
        },
        “week_2”: 
        {
            “weekly_work_schedule__total_hours_highway_operator”: {“2020-09-25”: 39},
            “weekly_work_schedule__total_hours_other”: {“2020-09-25”: 22},
            “calculate_overtime__overtime_worked_hours”: {“2020-09-25”: null},
            “work_category_majority_type”: {“2020-09-25”: null}
        },
        “week_3": 
        {
            “weekly_work_schedule__total_hours_city_operator”: {“2020-09-25": 31},
            “weekly_work_schedule__total_hours_highway_operator”: {“2020-09-25": 7},
            “weekly_work_schedule__total_hours_other”: {“2020-09-25": 23},
            “calculate_overtime__overtime_worked_hours”: {“2020-09-25": null},
            “work_category_majority_type”: {“2020-09-25": null}
        },
        “week_4”: 
        {
            “weekly_work_schedule__total_hours_city_operator”: {“2020-09-25”: 22},
            “weekly_work_schedule__total_hours_highway_operator”: {“2020-09-25”: 27},
            “weekly_work_schedule__total_hours_other”: {“2020-09-25”: 28},
            “calculate_overtime__overtime_worked_hours”: {“2020-09-25”: null},
            “work_category_majority_type”: {“2020-09-25”: null}
        }
    }
}
```

<b>Part 2</b> - Calculate Period OT - Code indentation is preserved in edit mode for this page.

```
{
    “persons”:  --> This the root of the OpenFisca JSON structure and is mandatory for all OpenFisca requests 
    {   
        “Calculate Averaging OT”:  --> This Tag can be named anything but represents the weekly work schedule for one individual
        {
            “calculate_overtime__total_overtime_clc_hours”: {“2020-09-25": 92},  --> Enter the sum of all other and bus overtime hours owed from Step 1  
            “calculate_overtime__number_of_averaging_scheduled_clc_weeks”: {“2020-09-25": 5},  --> Enter the total number of weeks for other or bus from Step 1 
            “calculate_overtime__total_overtime_cmvo_and_hmvo_hours”: {“2020-09-25": 159},  --> Enter the sum of all HMVO and CMVO overtime hours owed from Step 1
            “calculate_overtime__total_averaging_scheme”: {  “2020-09-25": null} --> This field calculates the total overtime owed for the averaging scheme.
        }
    }
}
```