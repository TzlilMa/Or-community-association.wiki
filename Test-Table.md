<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/tzlil/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/tzlil/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Arial, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl66
	{white-space:normal;}
.xl67
	{text-align:left;
	vertical-align:top;
	white-space:normal;}
.xl68
	{color:black;
	font-size:12.0pt;
	font-family:David, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	border-top:.5pt solid black;
	border-right:.5pt solid red;
	border-bottom:.5pt solid red;
	border-left:.5pt solid red;
	white-space:normal;}
.xl69
	{color:black;
	font-size:12.0pt;
	font-family:David, sans-serif;
	mso-font-charset:0;
	mso-number-format:"\@";
	text-align:left;
	vertical-align:top;
	border-top:.5pt solid black;
	border-right:.5pt solid red;
	border-bottom:.5pt solid red;
	border-left:.5pt solid red;
	white-space:normal;}
.xl70
	{color:black;
	font-size:12.0pt;
	font-family:David, sans-serif;
	mso-font-charset:0;
	mso-number-format:"\@";
	text-align:left;
	vertical-align:top;
	border-top:.5pt solid black;
	border-right:.5pt solid red;
	border-bottom:.5pt solid red;
	border-left:.5pt solid red;
	background:white;
	mso-pattern:black none;
	white-space:normal;}
.xl71
	{color:black;
	font-size:12.0pt;
	font-family:David, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	border:.5pt solid red;
	white-space:normal;}
.xl72
	{color:black;
	font-size:12.0pt;
	font-family:David, sans-serif;
	mso-font-charset:0;
	mso-number-format:"\@";
	text-align:left;
	vertical-align:top;
	border:.5pt solid red;
	white-space:normal;}
.xl73
	{font-size:12.0pt;
	font-family:David, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	white-space:normal;}
.xl74
	{font-weight:700;
	font-family:David, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:top;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl75
	{font-family:David, sans-serif;
	mso-font-charset:0;
	white-space:normal;}
-->
</head>

<body link=blue vlink=purple>


Test ID | Test Description | Precondition | Test Steps | Test Data   (Inputs) | Expected   Results | Actual Results | Pass/Fail
-- | -- | -- | -- | -- | -- | -- | --
1 | View list of   inquiries | Admin must be   logged in | 1. Log in as   admin     2. Navigate to 'My Inquiries' page.            3. view inquiries without response. | User must sent   inquriy | List of user's   inquiries is displayed |   |  
2 | View   inquiry details | Admin   must be logged in | 1.   Log in as admin     2. Navigate to 'My Inquiries' page     3. Select an inquiry |   | Details   of the selected inquiry are displayed |   |  
3 | Respond   to an inquiry | Admin   must be logged in | 1.   Log in as admin     2. Navigate to 'Inquiries Received' page     3. Select an inquiry     4. Enter response     5. Click 'Submit Response' | Response   text | Response   is saved and inquiry status is updated, and the sender receive the response. |   |  
4 | Add   a new event | Admin   must be logged in | 1.   Log in as Admin     2. Navigate to calendar page     3. Select date     4. Add event details     5. Click 'Add Event' | Event   details (title, date, time, description, location) | Event   is added and displayed on calendar |   |  
5 | Edit   an existing event | Admin   must be logged in | 1.   Log in as Admin     2. Navigate to calendar page     3. Select date     4. Select event to edit     5. Edit event details     6. Click 'Save' | Event   details (title, date, time, description, location) | Event   is updated and changes are reflected on calendar |   |  
6 | Add   new information to subject | Admin   must be logged in | 1.   Log in as Admin     2. Navigate to subject management page     3. Select subject     4. Enter information     5. Click 'Save' | Subject   information (text) | Information   is saved and displayed on subject page |   |  
7 | Edit   existing subject information | Admin   must be logged in | 1.   Log in as Admin     2. Navigate to subject management page     3. Select subject     4. Edit information     5. Click 'Save' | Subject   information (text) | Information   is updated and displayed on subject page |   |  
8 | View   personal calendar | User   must be logged in | 1.   Log in     2. Navigate to personal calendar page |   | Personal   calendar with events is displayed |   |  
9 | Register   for an event | User   must be logged in and event must be available for registration | 1.   Log in     2. Navigate to events page     3. Select event     4. Click 'Register' |   | User   is registered for the event |   |  
11 | Register for an event | User must be logged in and event   must be available for registration | 1. Log in     2. Navigate to events page     3. Select event     4. Click 'Register' |   | User is registered for the event   and a message will be send of success, after the rejwstration the event will   be on the user personal calender |   |  
12 | Cancel event registration | User must be logged in and   registered for the event | 1. Log in     2. Navigate to personal calander     3. Select event     4. Click 'Cancel Registration' |   | User's registration for the   event is canceled, a message will be sent to the user and the eveny wont be   on his personal calander |   |  
13 | View personal information | User must be logged in | 1. Log in     2. Navigate to personal information page |   | User's personal information is   displayed |   |  
14 | Update personal information | User must be logged in and   viewing personal information | 1. Log in     2. Navigate to personal information page     3. Click 'Edit'     4. Update information     5. Click 'Save' | Updated information | User's personal information is   updated and added to database |   |  
15 | Share personal story | User must be logged in and chose   to share the personal story | 1. Log in     2. Navigate to 'Personal Information' page     3.  Enter story details     4. Click 'Publish' | Story details | Story is published and available   to community in the story page |   |  
16 | Submit new inquiry | User must be logged in | 1. Log in     2. Navigate to inquiries page     3. Click 'Submit New Inquiry' and select inqury subject      4. Fill in form     5. Click 'Submit' | Inquiry details and inquiry   subject | Inquiry is recorded and   confirmation is sent |   |  
17 | View past inquiries | User must be logged in | 1. Log in     2. Navigate to inquiries page     3. View past inquiries |   | List of past inquiries and   statuses is displayed. Only inquiry of the last 3 months |   |  



</body>

</html>
