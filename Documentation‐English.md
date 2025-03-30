# Archery Tournament Manager

An application to manage archery tournaments.

The app supports multi-day tournaments with one or multiple events (rounds) per day.

Manage tournament registrations. Enter registrations manually or import registrations from a csv file.
 
Define archers participating in each round and organize them into groups. Define the groups manually or
use automated, rule-based group assignment. Grouping rules can be defined in the app. 

Enter archer scores and show the result for the round. The app also provides an overall result
for multi-day/multi-round tournaments. You can define evaluation categories to structure the result, i.e.
you can configure which archers are evaluated together.

The app comes with a set of built-in bow styles and age groups you can pick from, but can also create custom archer bow styles and age groups. You can easily define rule(s) for grouping of archers, and you can control structure of the result by defining evaluation categories.

## Tournament - Basics

You can set a tournament name, a tournament start date, a tournament description and you can specify who is organizing the tournament. This information will show on results, printouts and exported PDF documents.

The app has one <b>'active tournament'</b> at a time. The active tournament is the tournament you are working with. 

You can save the active tournament to the archive, and you can load the active tournament from the archive.

Each tournament consists of the elements outlined below.

### Registrations

You need to register archers for the tournament before you can assign them to events in the tournament.

You can enter registrations manually, or you can import registration from a CSV file with a well-defined
layout (see information shown on the import screen for details).

### Teams

The app supports archer teams. You can create teams and add archers to these teams. An archer can be only be in one team at a time. Team members can be of any age or gender, and can use any bow type. 

Event and overall tournament result will include team results. The team score is the sum of the team member scores.

### Tournament day

A tournament day has one or multiple events (rounds) taking place on that day.

### Events / Rounds

An event represents a single round on a tournament day.

You must define archers participating in the event, and then divide these archers into groups. 
Group assignment can be done manually, or you can run automated, rule-based group assignment.
The app has one built-in rule which does arbitrary group assignment, but you can easily define
your custom rule(s) for assigning archers to groups.

Once shooting is over, you enter archer scores, and you can eventually view the result
of the round.

## Steps to manage a tournament 

The steps required to manage a tournament are:

<ul>
<li>Configure app settings.</li>
  <ul>
  <li>Set 'organized by', once set it will automatically show in results, printouts and exported PDF documents.
  <li>Define custom bow styles and age groups, or use the built-in settings.</li>
  <li>Configure rule(s) for automated group assignment.</li>
  <li>Configure rule(s) for evaluation. Evaluation groups determine which archers are scored together.</li>
  <li>Define tie-break rules. Rules will be applied when archers have same score.</li>
  </ul>
<li>Create a new tournament.</li>
<li>Configure tournament settings.</li>
<li>Define tournament days and events/rounds on each day.</li>
<li>Manage registrations.</li>
<li>Define teams.</li>
</ul>

<p>
The following steps need to be repeated for every event/round:
</p>

<ul>
<li>Define archers participating in the event.</li>
<li>Assign archers to groups.</li>
<li>Enter scores.</li>
<li>Ensure evaluation groups and tie-break rule in settings are correct.</li>
<li>View event result.</li>
</ul>

<p>
If you have a multi-day / multi-event tournament you can
</p>

<ul>
<li>View overall result</li>
</ul>

## App settings

App settings are accessible from the start screen and from various other screens via the gearwheel icon.

### Bow styles

The bow types/styles used in a tournament.

The app does show IFAA bow types at first start. You can use these built-in bow types, but
you likely want to create custom bow styles. You can delete some or all of the IFAA bow types if
you do not use them.

Bow style name is limited to 8 characters in length and must be all uppercase. The app will
automatically convert mixed / lowercase input to uppercase.

<p>
<b>Note:</b> if you plan to import registrations from a csv file you must ensure
values for bow style in the csv file are defined in settings before starting the import.
</p>


### Age groups

The age groups used in a tournament. 

The app comes with a set of built-in age groups. You can use these built-in age groups, but
you likely want to create custom age groups. You can delete some or all of built-in age groups
if you do not use them.

Age group name is limited to 12 characters. 

<p>
<b>Note:</b> if you plan to import registrations from a csv file you must ensure
values for age group in the csv file are defined in settings before starting the import.
</p>

### Evaluation groups


### Grouping rule


### Tie-breaking

There might be scenarios where multiple archers do have same number of points scored.
The app supports two criteria (tie-breakers) to define how to deal with such scenarios.

A tie-breaker is a positive number. It is on you to define what the number means (e.g. number of misses
, number of shots w/ highest possible score, etc.), and you have to ensure the value is
somehow captured for every archer during a round. You usually include tie-breakers on your scoring sheet.

Tie-breaker values are entered on the scoring screen, i.e. you can enter them 
when entering archer's points scored.

You can set a name for each tie-breaker. Name length is limited to 6 character. 
The name you set is shown on the scoring screen and in results.

You must specify if a higher value is better (check the option), or if a lower
value is better (uncheck the option). 


### Paper size

Ensure the paper size is what is used in your printer.
The parameter should be set automatically based on you system region setting, but you change it here if needed.


### Organization

Enter an optional organization name.
The organization name, if provided, will show on printed docs and other screens of the app.


## Printing

The app does support printing of selected data like registrations, groups and event / overall result.
A printer icon is shown when information shown can be printed. 

You can use the printing dialog to export data as PDF file instead of printing it.

<p>
Note: check the paper size in app settings before printing. Ensure paper size is what you use in your printer.
</p>




 


