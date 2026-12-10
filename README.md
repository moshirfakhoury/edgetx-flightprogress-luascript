**Flight Progress – EdgeTX Flight Logging And Tracking System**

**V3 COMING SOON**

**Overview:**

Flight Progress started as a lightweight EdgeTX flight logging tool, automatically recording flight activity for each model directly to the transmitter's SD card. Over time, it has evolved through several major releases into a comprehensive RC flight management system.

What began as automatic flight logging has grown to include detailed flight history, manoeuvre practice tracking, crash and maintenance logging, budget management, and extensive statistics for analysing and comparing models.

With each release, the system has become more powerful and flexible. V2 introduced dedicated per-model configuration, expanded logging features and separate widget dashboards. V2.1 built on these improvements, adding further functionality and refinements.

V3 takes the next big step: the separate statistics widget dashboards have been integrated into the Flight Progress application itself. With centralised preferences, improved navigation and dedicated sections for flying statistics, manoeuvre practice, crashes, maintenance and budget tracking, everything is now accessible from one place – with less setup and less hassle.

Flight Progress continues to run entirely on the transmitter, with each model maintaining its own log files and all logging, configuration and data management handled directly on the radio.

-----------------------------------------------------------------------------------------------------

<img width="1194" height="678" alt="image" src="https://github.com/user-attachments/assets/7359cec1-1cc5-4a6a-bf91-bf9b35b1bdd1" />

**V2.1 Update - Release Date 24/09/2026 - Built & Tested on TX16S MK2**

**What's New in V2.1**

**1. Configurable Flight Count Time**

In V2.1 the flight count time is no longer hardcoded to 60 seconds. Users can now configure the minimum flight duration directly in the Lua script, allowing them to decide how long a model must be flying before the system counts it as a flight. For example, setting the value to 45 seconds means the system will count the flight once the model has been flying for at least 45 seconds. This gives users greater flexibility to tailor the flight counting behaviour to their preference.

**2. Configurable Maintenance Mode POS Switch**

In V2.1 the Maintenance Mode switch is no longer hardcoded to 6POS5. Users can now configure which 6-position switch setting is used for Maintenance Mode directly from the Flight Progress setup. The selected value is stored in the model’s config file and automatically used by the background script. For example, setting the value to 4 means that 6POS4 will activate Maintenance Mode. Setting the value to 0 disables Maintenance Mode completely, allowing flight logging to operate normally regardless of the 6-position switch. This gives users greater flexibility to choose the switch position that best suits their transmitter setup and preferences.

**3. New Flying Calendar Dashboards**

V2.1 adds two calendar dashboards to the fltprgW2 widget, giving pilots a visual overview of when they flew throughout each month.

- Dashboard 5 – Current Model Calendar
  - Displays a monthly calendar for the currently selected model.
  - Highlights days the model was flown and shows the number of flights for each day.
  - Shows the model's first recorded flight date.
  - Displays the total flight count and flight hours for the selected month.
  - Use CH1 to move forwards and backwards through months.

- Dashboard 6 – All Models Calendar
  - Displays a combined monthly calendar for all configured models.
  - Highlights days when any configured model was flown and shows the combined number of flights for each day.
  - Displays the total flight count and flight hours across all models for the selected month.
  - Use CH1 to move forwards and backwards through months.

**The calendar automatically handles different month lengths, leap years, year changes, multiple flights on the same day, and both individual and combined model flight history.**

**The existing four dashboards remain unchanged, giving fltprgW2 a total of six dashboards:**
- Dashboard 1 – Model Comparison
- Dashboard 2 – Weekly / Monthly Comparison
- Dashboard 3 – Monthly Model Comparison Graph
- Dashboard 4 – Monthly Model Comparison Data
- Dashboard 5 – Current Model Calendar
- Dashboard 6 – All Models Calendar

**Bug Fixes in V2.1**

- Fixed an issue where scrolling in the Crash Details Widget was not functioning correctly.
- Fixed an issue in the Model Stats Widget where the Last Flight Date was taken from the last row in the file, even when that row had a flight count of 0. The widget now correctly uses the date from the most recent row - with a flight count of 1.
- Fixed an issue in the Budget Summary Dashboard where the Remaining value overlapped with the "Remaining" label.

**Installation V2.1:**
- Same as Flight Progress V2

<img width="478" height="271" alt="image" src="https://github.com/user-attachments/assets/dff3754f-aeed-4d78-83c3-c67006eecd07" />

<img width="481" height="271" alt="image" src="https://github.com/user-attachments/assets/bc220dd8-f232-47ab-b64c-7f5fd5a5c896" />

<img width="480" height="269" alt="image" src="https://github.com/user-attachments/assets/b0c4063b-1add-4fcb-82cf-c1ac5f07e407" />


-----------------------------------------------------------------------------------------------------

<img width="1138" height="645" alt="image" src="https://github.com/user-attachments/assets/da82f000-1316-4749-9526-7281e292d02e" />

**V2 Update - Release Date 23/06/2026 - DISCONTINUED**

**V2.1 builds upon V2 with additional improvements and bug fixes. Please use V2.1 instead if your using TX16S MK2.**

Flight Progress V2 introduces major improvements, new features, and a much more flexible system architecture.

**What's New in V2**

**Dedicated Per-Model Configuration Files**

Flight Progress no longer uses GV6 for configuration. Each model now uses its own dedicated configuration file, making setup easier, freeing up GV6 for other uses, and allowing future features to be added without global variable limitations.

**Custom Maneuver File Support**

Maneuvers are no longer hard-coded into the Lua scripts. They are now loaded from a dedicated text file, making it easy to add, edit, or completely customise maneuvers without modifying Lua code.

**New Maintenance Detail Logging**

Maintenance tracking has been significantly expanded. Previously, only maintenance summaries were recorded. V2 adds a dedicated Maintenance Details system, allowing detailed service records to be logged and reviewed directly on the transmitter.
Maintenance detail entries now also support user-selectable service dates, allowing maintenance performed in the past to be logged accurately.

**New Budget Tracking System**

A completely new Budget Tracking feature has been added, allowing users to log model-related spending, credits, repairs, maintenance costs, and other expenses directly on the transmitter.

**Enhanced Crash Logging**

Crash logging has been expanded to provide more detailed records. Users can now specify the crash date rather than being restricted to the current date, allowing historical crashes to be logged accurately.

Crash entries can also include a crash reason:
- Pilot Error
- Mechanical Fault
- Electronic Fault
- Other

**Improved History Entry Validation**

The History Entry system has been enhanced to improve data accuracy and prevent invalid records. History dates now default to the current year and month, reducing setup time and making manual entry easier. Additional validation has also been added to prevent invalid year or month values from being saved, helping ensure clean and reliable historical flight data.

**V2 Widget Dashboards Enhancements**

**Flight Stats Widget (fltprgW1)**

Now includes a Budget Dashboard, allowing you to:
- View budget history
- Filter by year
- Search notes
- Track total spend and credits
- Scroll through detailed records directly on the transmitter

**Maintenance Tracker Widget (fltprgW5)**

Now includes a Maintenance Details Dashboard, allowing you to:
- View full maintenance history
- Filter by year
- Search service records
- Scroll detailed maintenance entries
- Review service type, operation, and item history

**Crash Tracker Widget (fltprgW3)**

The Crash Tracker Widget has been expanded with a second dashboard, allowing users to switch between the original crash summary view and a new Crash Details dashboard. The new dashboard provides a detailed breakdown of crash causes, including Pilot Error, Mechanical Fault, Electrical Fault, and Other/Historical records, while also allowing users to browse individual crash entries with year filtering and scrolling support directly on the transmitter. This enhancement provides much greater visibility into crash history while remaining fully compatible with existing Flight Progress data files.

**V2 Improvements**

- Easier setup and configuration
- More expandable architecture for future features
- Improved data handling and parsing
- Improved scrolling, searching, and filtering
- Better dashboard usability and navigation
- More detailed maintenance and crash records
- More detailed model tracking and history

**Important**

V2 includes major changes and improvements. It is strongly recommended that all widgets are updated to the latest versions.

**Installation V2:**
- Download the Flight Progress - V2 ZIP file
- Extract the contents of the ZIP file
- Find the last folder named Flight Progress - V2 (it contains FlightProgress V2.lua, fltbg.lua, FlightProgress folder, fltprgW1-5 folders & 3 WAV files)
- Copy FlightProgress V2.lua and paste into your transmitter's /SCRIPTS/TOOLS folder
- Copy FlightProgress folder and paste into your transmitter's /SCRIPTS/TOOLS folder
- Copy fltbg.lua and paste into your transmitter's /SCRIPTS/FUNCTIONS folder
- Copy fltprgW1-5 folders and paste into your transmitter's /WIDGETS folder
- (Optional) If you want to use the included sound file, copy them into SDCard/SOUNDS/en 

**Transmitter Setup:**
- Click on the SYS button
- Navigate to Global Functions 
- Add a new Function with the below settings
  - Trigger = ON
  - Function = Lua Script
  - Value = fltbg
  - Repeat = On
  - Enable = True

-----------------------------------------------------------------------------------------------------

**Original Flight Progress Overview - DISCONTINUED** 

**Please use V2.1 instead or TX16S MK2 or V3 for TX16S MK3**

**Features:**
- Automatic flight detection
  Starts and stops logging automatically based on motor and optional arm switch positions. Arm and motor switches and on positions are fully configurable. 

- Per-model log files
  Each model uses its own modelname.txt file for completely independent tracking. Data is organised across four files to ensure the widgets remain fast and responsive.

- Flight time tracking
  Records start time, end time, total duration, and flags valid flights (>60 seconds).

- Maneuver tracking
  Select a 3-digit maneuver ID (000–999) to record what you are practicing during that flight.

  You can also use the RS slider for quick control:
  - Top position → records Maneuver 1
  - Middle position → records Maneuver 2
  - Bottom position → records 0 (no maneuver)

  The bottom position is useful for free-flying sessions, allowing flights without a practice focus to be logged cleanly without changing the Lua Setup page.

- Yearly flight target
  Set a 3-digit yearly flight goal that is stored with every log entry for progress tracking and analysis.

- Crash logging
  One-button crash entry that instantly appends a crash record without editing previous lines (safe and memory efficient).

- Maintenance logging
  One-button maintenance entry that instantly appends a service record with date and time without editing previous lines.
  Supports selectable service types including Full Service, Part Service, Inspection Only, and Crash Repair for accurate maintenance history tracking.

- Historical flight entry
  Dedicated “Enter Flight History” page allows manual backfilling of past data:
  - Date (YYYY-MM)
  - Number of flights
  - Total duration (seconds)
  - Crash count
  - Yearly target for that period

  Entries are appended as historical records so older seasons or months can be added without affecting live logs.

- Line type tagging
  Each log row is tagged with a line type:
  - L = Live (automatic or crash events)
  - H = Historical (manual entries)
  - S = Service (manual entries)
  - C = Crash (manual entries)
  This makes filtering and analysis in spreadsheets easy.

- Maintenance mode (6POS5)
  The radio’s 6POS5 panel button temporarily disables all flight logging.
  While active, the Functions script ignores motor/arm activity and no entries are written to the log file.
  This is ideal for bench testing, setup, or maintenance work where motors may run briefly and you don’t want extra log lines.
  Logging automatically resumes as soon as the button is released.

- Log File Format
  - Each line contains: ModelName,Date,StartTime,EndTime,Flight,TimeSeconds,Maneuver,Crash,YTarget,LineType,SrvType,SrvFltNbr
  - Example: MyModel,2026-02-17,14:32:10,14:38:22,1,372,363,0,200,L,Z,0

- Update Summary Data
  A single button updates your live flight data into one summary line per year. This keeps the widgets fast and responsive with no delays, while preserving your complete flight history in the main model file.

- Append-only & safe
  No file editing, parsing, or rewriting — only appending. This maximizes reliability and minimizes SD wear.

- Low memory footprint
  Designed specifically for EdgeTX radios — no large file parsing or heavy processing.

- Fully transmitter-side
  Everything runs directly on the radio. No PC, scripts, or external software required.

- Sound files included in the zip file

- Included Widgets:
  Flight Progress includes five dedicated widgets:
  - Flight Stats
  - Model Count Comparison
  - Crash Tracker
  - Maneuver Tracker
  - Maintenance Tracker

  These widgets provide clear visual insight into flying activity, progress, reliability, and maintenance status.
  All widgets support optional year filtering, allowing you to view statistics for a specific year or lifetime totals.
  

**Widgets Overview:**

Flight Progress includes five powerful widgets that give you real-time insight into your flying, training, crashes, and maintenance. Each widget reads directly from your model’s Flight Progress log files and updates automatically. These widgets can be added to any EdgeTX screen and customised by year where applicable.


1. Model Stats Widget (fltprgW1)
  The Model Stats widget provides a complete statistical overview of your model’s activity.
  It displays:
    - Total lifetime flights
    - Total flight duration
    - Total crashes
    - Total services performed
    - Current year statistics
    - Previous year statistics
    - Optional additional year comparison
    - Flight target progress (% achieved)
    - Number of maneuvers practiced this year
    - Maneuvers currently in progress
    - Bar chart comparing yearly flight totals
    - Target achievement indicator
    - Crash percentage indicator
    - Maneuver count indicator
    - Date of last fligh
  The current year flight target is read directly from your radio’s Flight Progress configuration.
  This widget gives you an instant overview of your model’s performance and progress.


2. Model Comparison Widget (fltprgW2)
  A multi-dashboard widget for comparing and analyzing flight data across up to 9 models. View total flight counts, weekly activity, and monthly trends, with optional year filtering or lifetime totals. Includes a bar    chart comparison, weekly/monthly summary, a per-model monthly line graph, and a full monthly data table. Layout is responsive and color-coded for clear, easy reading.

  Controls: The LS slider selects the dashboard (comparison, trends, or monthly view). When in the monthly view (LS up), the SH switch toggles between the graph and table display.


3. Crash Tracker Widget (fltprgW3)
  The Crash Tracker widget provides a detailed view of your model’s crash history. You can view lifetime totals or filter by a specific year. This makes it easy to spot trends, review recent incidents, and   compare your crash rate year-to-year.
  It displays:
    - Total number of flights
    - Total number of crashes, including historical crashes
    - Crash percentage based on total flights
    - Current year crash total compared with last year
    - The date and time of the last 10 crashes, shown in order with the most recent first


4. Maneuver Tracker Widget (fltprgW4)

   The Maneuver Tracker widget tracks your training progress across all maneuvers and models. It helps you monitor structured practice, identify strengths and weaknesses, and visualize your most practiced maneuvers.    Perfect for pilots working toward certifications or improving flying skills.

   The widget includes 3 dashboards:

   Dashboard 1 – Active Model Maneuver Tracker

   - List of maneuvers performed
   - Total flights per maneuver
   - Total flight time per maneuver
   - Crash count per maneuver
   - Last flown date
   - Total maneuver flights
   - Practice percentage

   Dashboard 2 – Maneuver Analytics (All Models)

   - Most practiced maneuver
   - Least practiced maneuver
   - Highest crash rate
   - Neglected maneuvers
   - Current focus maneuvers
   - Random recommended next practice

   Dashboard 3 – Top Practiced Maneuvers (All Models)

   - Visual Top 10 maneuver ranking
   - Horizontal bar graph comparison
   - Ranked by total maneuver flight count

All dashboards support optional yearly filtering.


5. Maintenance Tracker Widget (fltprgW5)
  The Maintenance Tracker widget helps ensure your model is serviced on time. This helps prevent mechanical failures and keeps your model reliable.
  It tracks:
    - Last service date / flight number
    - Service due date / flight number
    - Days / flights remaining until next service
    - Total services performed this year and last year
    - Days since last service
    - Date of last 3 services
    - Totals per service typ
    - Clearly display when service is due or overdue
    - Supports Date-based or Flight based service tracking
    - Writes to Global Variable 6 FM0, allowing you to use logical switches and special functions to trigger reminders.
    Value meanings: 0 = no service due, 2 = service due soon, 1 = service overdue.


**Data Storage & Performance:**

Flight Progress stores data separately for each model, ensuring completely independent tracking, maximum performance, and full history preservation. All files are created and managed automatically.


Master Flight Log:
Each model records every flight in its own ModelName.txt file. This is the permanent master log and contains complete flight details including date, duration, maneuver, crashes, and targets. This file is never modified, ensuring your full flight history is always preserved.


Yearly Summary File:
Flight Progress maintains a live summary file called ModelName_S.txt. Widgets read this file to display totals instantly without needing to scan the full log. When the Update Summary Data button is pressed, this file is overwritten and rebuilt into one summary line per year. This keeps widget performance fast while your complete history remains safely stored in the master log.


Operations File:
The ModelName_O.txt file stores crashes, maintenance, and historical entries. This includes crash dates and times, service records, and manually entered history. This allows accurate crash tracking, maintenance scheduling, and correct lifetime totals.


Maneuver Summary File:
The ModelName_M.txt file stores summarized maneuver data, including total flights, total duration, and the last performed date for each maneuver. This allows the Maneuver Tracker widget to load instantly and display lifetime or yearly maneuver progress without delay.


**Installation:**
- Download the FlightProgressPack ZIP file
- Extract the contents of the ZIP file
- Find the last folder named FlightProgressPack (it contains FlightProgress.lua, fltbg.lua, FlightProgress folder, README.txt and fltprgW1-5 folders)
- Copy FlightProgress.lua and paste into your transmitter's /SCRIPTS/TOOLS folder
- Copy FlightProgress folder and paste into your transmitter's /SCRIPTS/TOOLS folder
- Copy fltbg.lua and paste into your transmitter's /SCRIPTS/FUNCTIONS folder
- Copy fltprgW1-5 folders and paste into your transmitter's /WIDGETS folder
- (Optional) If you want to use the included sound file, copy them into SDCard/SOUNDS/en

**Transmitter Setup:**
- Click on the SYS button
- Navigate to Global Functions 
- Add a new Function with the below settings
  - Trigger = ON
  - Function = Lua Script
  - Value = fltbg
  - Repeat = On
  - Enable = True

Configure the below Steps for each model:
- Click the MDL button
- Navigate to Global Variables
- Click on GV6
- Click Edit
- Enable FM2 to FM8

<img width="479" height="271" alt="image" src="https://github.com/user-attachments/assets/e6073256-6d48-4aff-a683-590a11180cd2" />

<img width="478" height="271" alt="image" src="https://github.com/user-attachments/assets/de3e2254-1123-429c-87a4-0e4c16a9bb3a" />

<img width="478" height="271" alt="image" src="https://github.com/user-attachments/assets/af4b1e05-3b79-4c45-b124-4a057e7751ee" />

<img width="477" height="271" alt="image" src="https://github.com/user-attachments/assets/a1b6e52b-1490-4f0c-b0bf-9b38c2bb227b" />

<img width="478" height="272" alt="image" src="https://github.com/user-attachments/assets/d156ee1f-5ad6-4490-af99-8f839c55a0a0" />

<img width="478" height="270" alt="image" src="https://github.com/user-attachments/assets/d3cdeb61-b81f-4b33-8b40-2fc6d3f95240" />

<img width="480" height="273" alt="image" src="https://github.com/user-attachments/assets/efb62013-d7ab-41ca-9efe-bd31075e64dc" />

<img width="479" height="272" alt="image" src="https://github.com/user-attachments/assets/7b1d18c2-5bce-48d9-83b0-4411be92fde4" />

<img width="478" height="273" alt="image" src="https://github.com/user-attachments/assets/309240ff-3041-49af-9d43-53ed193ae40b" />

<img width="480" height="273" alt="image" src="https://github.com/user-attachments/assets/56a31971-2230-4419-8c7a-21a9b4f6ea88" />

<img width="478" height="271" alt="image" src="https://github.com/user-attachments/assets/0cfdadc6-b7d6-45e3-b378-6cd579e5df08" />

<img width="484" height="275" alt="image" src="https://github.com/user-attachments/assets/4130498e-6661-4ac6-9d09-4a4c8d641eb1" />

<img width="480" height="272" alt="image" src="https://github.com/user-attachments/assets/3e132296-3cf2-4b50-8136-39edced17714" />

<img width="477" height="270" alt="image" src="https://github.com/user-attachments/assets/c54cbb43-69a0-4c17-b7e0-32ca1a297ccb" />

<img width="479" height="272" alt="image" src="https://github.com/user-attachments/assets/500f0400-481d-4ae5-b37e-6059d51ed86e" />

<img width="483" height="274" alt="image" src="https://github.com/user-attachments/assets/1fe708a1-f28b-4179-97c9-109764d0be68" />


















