# splunk_dashboard_SSH_LOG_Anlysis
Objective
# Lab Set up
# Task0: Setting up Time Range
Add Time Range Button
Click on Add Input
Select Time and click on pencil icon
Set Label to Time Range and Token time_range
Again Add Input
Select Submit
Note: For all future panel, set the time to time_range for consistency.
<img width="1000" height="325" alt="image" src="https://github.com/user-attachments/assets/748866bf-7be2-40c3-a346-173948dbd82b" />

<img width="787" height="526" alt="image" src="https://github.com/user-attachments/assets/7109574e-0008-426e-a045-3a54b6531cfc" />



# Task1: Authentication Overview Panels
Goal: Give a quick summary of SSH activity.
1. Total SSH Events
Click on Add Panel
Under New, choose Single Value
Use Shared Time Picker time_range
Set Content Title to "Total SSH Events"
Enter the Search String as below
source="ssh_logs_new.json" host="LAPTOP-1HDC9PNI" sourcetype="_json"
 | stats count AS "Total SSH Events"
Successful Logins
<img width="712" height="407" alt="image" src="https://github.com/user-attachments/assets/3646f0d2-a196-4f29-beea-2380336ec83b" />

2. Successful SSH Login
Click on Add Panel

Under New, choose Single Value

Use Shared Time Picker time_range

Set Content Title to "Successful Logins"

Enter the Search String as below:

source="ssh_logs_new.json" host="LAPTOP-1HDC9PNI" sourcetype="_json" event_type="Successful SSH Login" 
| stats count AS "Successful Logins"

<img width="712" height="417" alt="image" src="https://github.com/user-attachments/assets/35d87fb5-7532-4178-b85e-49252785bde3" />

3. Failed Logins
Click on Add Panel
Under New, choose Single Value
Use Shared Time Picker time_range
Set Content Title to "Failed Logins"
Enter the Search String as below:
source="ssh_logs_new.json" host="LAPTOP-1HDC9PNI" sourcetype="_json" event_type="Failed SSH Login"
| stats count AS "Failed Login"

<img width="711" height="412" alt="image" src="https://github.com/user-attachments/assets/f1e50468-11fd-44cc-bbf3-4da28d5bbf56" />

   
4. Connection without Authentication
Click on Add Panel

Under New, choose Single Value

Use Shared Time Picker time_range

Set Content Title to "Connection without Authetiction"

Enter the Search String as below:

source="ssh_logs_new.json" host="LAPTOP-1HDC9PNI" sourcetype="_json" event_type="Connection Without Authentication" | stats count as "Connection Without Authentication"

<img width="710" height="415" alt="image" src="https://github.com/user-attachments/assets/bb51bcb4-9c0d-4a2b-8898-b06907c708c2" />


5. Failed SSH Login by IPS
Click on Add Panel
Under New, choose Single Value
Use Shared Time Picker time_range

Set Content Title to "Failed SSH Login by IPS"


Enter the Search String as below:

source="ssh_logs_new.json" host="LAPTOP-1HDC9PNI" sourcetype="_json" event_type="Failed SSH Login" | top id.orig_h

<img width="702" height="411" alt="image" src="https://github.com/user-attachments/assets/feb6b5ed-9266-4969-b5bd-5e2cfb2ec50c" />


Lab Images
<img width="1912" height="557" alt="image" src="https://github.com/user-attachments/assets/72e24fc1-0729-45d1-b236-8108ac110160" />

