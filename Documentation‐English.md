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

Event and overall tournament result will (optionally) include team results. Team score is the sum of the team member scores.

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

## Manage a tournament 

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


#### Printing
<p>
Some data, like registrations, groups and results, can be printed or exported as PDF file via print dialog.
Please check the paper size in settings before printing. Ensure paper size is what you use in your printer.
</p>




 


