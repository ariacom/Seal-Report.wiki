For end-users and especially report designers, the product aims to be **self-documented** as a description is displayed for each field edited.

**Quick start guides**  for building reports are available at the <a href="https://sealreport.org" target=_blank>Seal Report</a> Web site.

Use the <a href="https://sealreport.org/forum" target=_blank>Seal Report Forum</a> to get free support, information and hints on the product.

**Code samples** for report executions and web interfaces can be found in the **TestAndSamples** project of the solution.

## Overview
![Seal Overview](https://sealreport.org/Images/overviewSeal.png)

## Main Entities: Repository and Reports 
The Seal Repository stores all the entities managed by Seal Report: Data Sources, Devices, and Reports.  
In addition, the repository contains extra folders for the Settings (configuration and dictionary for translations), the Views (used to render report result), the Security (configuration and providers) and the Themes (used for choosing basic colors).  
The repository root folder is located in "C:\ProgramData\Seal Report Repository".

A report is composed of Data Sources, Models, Views and optional Tasks, Outputs and Schedules.
The report may also reference Views Templates and Themes located in the repository.
* **Data Sources** contain the descriptions of database connections, tables, joins and columns.
* **Models** define how to generate the ResultSet (Data Table) and Series from a single SQL Statement.
* The **Views** are used to generate a HTML document from the **Models** using Razor parsing and rendering.
* **Output** and **Schedule** can be defined to automate report generation (e.g. Sending an Email every morning).
* **Tasks** may be defined to perform SQL or Script tasks.

## Product Components
Seal Report is composed of the Server Manager application, the Report Designer application, the Web Report Server and the Task Scheduler.
* The **Server Manager** application edits repository Data Sources, Devices and is used to perform administrative tasks (checking sources and reports, publishing web site).
* The **Report Designer** application edits and executes reports.
* The **Web Report Server** (a MVC4 Web application published on IIS) allows the end-users to edit and execute the reports published from the Web.
* The **Task Scheduler** (a console application) is invoked by the Windows Task Scheduler to schedule report execution on a Device (folder or email).

## Repository Folders
* **Assemblies:** additional DLL (*.dll) that can be referenced in all Razor scripts.
* **Databases:** dedicated folder for local database files.
* **Devices:** the device configurations (*.scfx) used by the report output.
* **Logs:** the daily log files (*.txt).
* **Reports:** the reports (*.srex), files and sub-folders published by the Web Report Server.
* **Security:** the security defined for the Web Report Server (Security.xml) and a sub-folder containing the security providers (*.cshtml) available.
* **Settings:** the Server configuration (Configuration.xml) and the translation files (*.csv).
* **Sources:** the data source files (*.scfx) available for the reports.
* **SpecialFolders:** dedicated folder to store the personal folders managed by the Web Report Server.
* **SubReports:** the sub-reports (*.srex) referenced by an element in a data source.
* **Themes:** the report theme configurations (*.cshtml).
* **Views:** the view templates (*.cshtml) used by the report views with their configuration and their related JavaScript, CSS and image files.



## Seal Web Interface
The Web Report Server offers a simple interface to ease the integration of Seal Report into existing Web sites.<br>
  Check the API Description and Samples at <a href="https://sealreport.org/demo/WebInterfaceAPI.html" target="_blank">https://sealreport.org/demo/WebInterfaceAPI.html</a>


## Report Execution Steps

#### Step 1: Execute Report Tasks
Tasks are executed sequentially (SQL or C# Script) from the first to the last.
	
#### Step 2: Build Models
Models are executed in parallel (one model per thread).   
For each model:  
* Fill the model result table (_**DataTable**_)  
    If SQL Source: Run the '_Pre Load Script_' if any, build SQL, query the database, run the '_Post Load Script_' if any.  
    If No SQL Source: Build table definition using table source '_Definition Script_' and load it using either  the table source '_Default Load Script_' or the model '_Load Script_'.  
* Build the model pages: Create the pages (_**ResultPage**_) containing the page table (_**ResultTable**_) and data table (_**ResultTable**_)
* Create the model Summary Table (_**ResultTable**_) 
* Process the totals in the result tables
* Handle the '_Cell Script_' for each cell (_**ResultCell**_) in the Data tables and then in the Summary table.
* Calculate the series (this involves calls to '_Cell Script_' if any)
* Perform final sort.
* Execute any '_Final Script_' defined in the models.
 			
#### Step 3: Render Views
Recursively render report views from the first Report View to generate the result.

#### Step 4: Process Output
If any, process the output defined for the execution
* Check if the '_Pre Execution Script_' returns '0' or option to cancel if no records
* Execute the output on the selected Device
* Execute the '_Post Execution Script_'  

## Report Model Class Diagram
![Seal Class Diagram](https://sealreport.org/Images/sealClassDiagram.png)

## Report Result Class Diagram
![Repository Class Diagram](https://sealreport.org/Images/resultClassDiagram.png)

## Repository and Security Class Diagram
![Repository Class Diagram](https://sealreport.org/Images/repositoryClassDiagram.png)
