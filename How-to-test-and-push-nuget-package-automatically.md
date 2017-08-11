## Goal
Assume you are developing nuget package and wanna automate test and release new package versions. 
The following steps are expected:

For package project:
* update version
* build project
* run internal tests
* create new package

For consumer project with integration tests:
* update nuget package reference to newly built
* build project
* run integration tests
* if test run is successful, push new version of the package

## Solution
Add NuGet.CommandLine nuget package to your consumer test project

Add the following code blocks for consumer test project build events:
### Pre-build event 
```
set projname=MyProject
set projdir=$(SolutionDir)%projname%\
set nugetdir=%projdir%nuget
if $(Configuration)==Release (
del %nugetdir% /F /S /Q
cd %projdir%
..\packages\NuGet.CommandLine.4.1.0\tools\NuGet.exe pack -OutputDirectory %nugetdir% -Properties Configuration=$(Configuration)
..\packages\NuGet.CommandLine.4.1.0\tools\NuGet.exe update $(ProjectPath) -source %nugetdir%
)
```
### Post-build event 
```
setlocal enableDelayedExpansion
set projname=MyProject
set projdir=$(SolutionDir)%projname%\
set nugetdir=%projdir%nuget

IF $(Configuration)==Release (
"$(DevEnvDir)mstest.exe" /testcontainer:"$(TargetPath)"
IF !ERRORLEVEL!==0 (
forfiles /p %nugetdir% /c "..\..\packages\NuGet.CommandLine.4.1.0\tools\NuGet.exe  push @file -source <your nuget feed> -apikey <api key>" 
))
```

Switch solution to Release configuration and enjoy automated package testing and releasing process.