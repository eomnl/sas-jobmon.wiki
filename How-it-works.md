EOM DI Job Monitor periodically extracts flow, job, and schedule information from SAS metadata so that it knows what flows and jobs should run when. When a SAS batch job runs, Job Monitor records it’s start time, end time and return code. The web application integrates this information to surface it in an interactive web application. The following picture depicts this.

### Requirements
EOM DI Job Monitor depends on the following software products:
-	SAS 9.3 or higher including SAS Stored Process Web Application
-	LSF Process Manager
-	A database or SAS/SHARE


### Behind the scenes
What comes with a default SAS Installation
A SAS program that is scheduled in SAS Management Console’s Schedule Manager is submitted to LSF’s Process Manager Server. Process Manager starts the SAS program to run on a Logical SAS DATA Step Batch Server at a designated time. The command that Process Manager uses to start the SAS session is defined in the Command Line property of that Logical SAS DATA Step Batch Server
