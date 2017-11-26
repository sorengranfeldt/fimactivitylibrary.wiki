_Requires: build 1.6.0.1612 and later_

This activitity clears a single-valued attribute for a target object.

## Activity Parameters
| Parameter | Description |
| --- | --- |
| Title | Enter a title of your choice for the current workflow |
| Attribute | The name of the attribute on the target object that the workflow should clear / remove. If the attribute of the target has no current value, nothing is performed by the workflow |
## Usage example
The example workflow below will clear / remove the value of the attribute _peopleLastSeenDateTime_ on the target object hit by the workflow.

[[https://github.com/sorengranfeldt/fimactivitylibrary/wiki/images/clear-single-value.png|Clear Single Value]]

## Installing this activity
You can install this workflow by running the included PowerShell script 'Install-Workflows.ps1' with the parameter -CreateClearSingleValueActivity on the FIM Service server.

```powershell
.\Install-Workflows.ps1 -CreateClearSingleValueActivity
```

You need to make sure that the user execute the installation command above, has the appropriate permissions in the FIM Service to be able create an Activity Information Configuration object and be able to put a new DLL in the Global Assembly Cache (GAC).