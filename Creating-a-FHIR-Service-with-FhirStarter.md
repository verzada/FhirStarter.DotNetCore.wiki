# Short version

Install the nuget pacakges 
Detonator
Instigator

On your web server project, enable the project property `<CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>` under `<PropertyGroup>`. The property will copy all necessarry dll's to run your FHIR server.
