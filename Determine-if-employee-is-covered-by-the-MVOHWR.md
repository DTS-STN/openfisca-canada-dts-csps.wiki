_**All examples in this documented can be found in the postman files within the code base.**_

# Determine if employee is covered by the MVOHWR
All variables within the OpenFisca library are case sensitive (lower case only) and defined with default values so only variables where the default value is to be modified are required, although all variables (except where a calculation is required) can be set if so desired.  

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

