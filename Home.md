SQL Developer Reports

The SQL Developer Reports are provided as is without any warranty, please review them before using them.
These reports are targeted for DBA task in mind, I use them on my day to day activity so I hope they are useful to anyone else.

#SQL Developer Version
The reports run on the following version: Version 4.1.3.20

#RAC
Some of the reports are modified to work on RAC (gv$ views) but others don't. If you need to make it work on RAC please modify them accordingly.

#Installation
These are standard user reports and they can be imported in the standard way. 

Please the read how to do it in the following links:

http://www.thatjeffsmith.com/archive/2015/03/how-to-share-reports/

#Generic Reports
##log_switches.xml
Allows you to see the log switches on the database per day/hour.
The top panel it will show all the history of log switches aggregated by hour.
The bottom panel will show the detail of log switches for a day clicked on the top panel.

##long_operations.xml
**Supports RAC**
Display the long operations happening in the database, nothing complicated.

##session_browser.xml
Allows you to see all the sessions currently running on the database plus more detailed information for a selected session..
The top panel show all the sessions in the database with some generic information. SYSTEM and BACKGROUND sessions are filtered.
The bottom panel show session, process, waits, locks and more for a selected session.
##session_browser_unfiltered.xml
The same as session_browser.xml but without any filtering.

##table_locks.xml
**RAC Supported**
Display current locked objects.

##tablespace_size.xml
Display tablespace total, used, free, %used, %free space usage
temp_segment_by_user.xml
temp_usage.xml
top_10_schema_size.xml

#Data Guard Reports
dg_applied_sequences.xml
dg_processes_status.xml
dg_recovery_process_status.xml
dg_standby_logs.xml
dg_status.xml
dg_status_all_instances-run_on_primary.xml

#OEM Reports
oem_all_targets.xml
oem_asm.xml
oem_databases.xml
oem_hosts.xml
oem_listeners.xml
oem_pdbs.xml
oem_target_properties.xml
oem_target_types.xml

