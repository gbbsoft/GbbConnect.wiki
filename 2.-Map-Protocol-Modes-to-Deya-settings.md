Map Protocol Modes to Deya settings 

|Protocol Operation|Mode|SOC in TimeOfUse|Time in TimeOfUser|Charge A|
|---|---|---|---|---|
|Normal|default|5%|yes|no change|
|Charge|default|SOC%|yes|no change|
|Discharge|SellingFirst|SOC%|yes|no change|
|DisableDischarge|SellingFirst|5%|yes|change to 0, after change to previous value|