
## Summary (Summarize the bug encountered concisely)

Project name does not appear in the project header after creating a new project.


## Steps to reproduce     

1. Log in to GitLab.  
2. Navigate to Projects → New Project.  
3. Select “Create blank project.”  
4. Enter a valid project name, e.g., “AutomationTest01.”  
5. Set visibility to Private.  
6. Click “Create Project.”  
7. Observe the project dashboard page.   

   

## What is the current bug behavior?
The project is created, but the project name in the header is missing or appears blank.  
The top navigation header does not display the project name correctly.

     

## What is the expected correct behavior?
The header should clearly display the new project name, e.g., “AutomationTest01,” immediately after creation.  
The project dashboard should show the project name at the top of the screen.


     
## Relevant logs and/or screenshots
Not applicable for this assignment.  
Bug observed in the GitLab web interface (live environment).
      

## Possible fixes
- Check that the project metadata is fully loaded before rendering the header.  
- Confirm API response for project name is correctly bound to the UI component.  
- Add fallback logic to retry fetching project metadata if the initial request fails.


## Whom do you report/ Assign To/ Tags
Report to: Frontend UI team / GitLab Project Team  
Tags: ProjectPage, UI Bug, Medium Severity


## Priority
Medium – Functionality works but UI inconsistency may confuse users.
      
