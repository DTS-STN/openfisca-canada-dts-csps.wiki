_**All examples in this documented can be found in the postman files within the code base.**_

All variables within the OpenFisca library are case sensitive (lower case only) and defined with default values so only variables where the default value is to be modified are required, although all variables (except where a calculation is required) can be set if so desired.

**Note:** All of the OT calculations for the MVOHWR are 2 step processes and require summed fields to be added to the second request.  Details explained below. 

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
