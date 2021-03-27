## Calculate OT - Mixed Employment - Averaging Scheme

_**All examples in this documented can be found in the postman files within the code base.**_

All variables within the OpenFisca library are case sensitive (lower case only) and defined with default values so only variables where the default value is to be modified are required, although all variables (except where a calculation is required) can be set if so desired.

**Note:** All of the OT calculations for the MVOHWR are 2 step processes and require summed fields to be added to the second request.  Details explained below. 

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