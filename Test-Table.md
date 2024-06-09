<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/barcohen/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/barcohen/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">
<style>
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
	font-family:Calibri, sans-serif;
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
.xl63
	{font-weight:700;
	text-align:center;
	vertical-align:top;
	border:.5pt solid windowtext;}
.xl64
	{white-space:normal;}
-->
</style>
</head>

<body link=blue vlink=purple>


Test ID | Test Description | Precondition | Test Steps | Test Data   (Inputs) | Expected Results | Actual Results | Pass/Fail
-- | -- | -- | -- | -- | -- | -- | --
TC01 | View list of inquiries | User must be logged in & Admin Role | 1. Log in     2. Navigate to 'My Inquiries' page 3.view onlut inquiries that don’t and   respones | User must sent inquriy | List of user's inquiries is   displayed
TC02 | View inquiry details | User must be logged in | 1. Log in     2. Navigate to 'My Inquiries' page     3. Select an inquiry | N/A | Details of the selected inquiry are   displayed
TC03 | Respond to an inquiry | User must be logged in | 1. Log in     2. Navigate to 'Inquiries Received' page     3. Select an inquiry     4. Enter response     5. Click 'Submit Response' | Response text | Response is saved and inquiry status   is updated
TC04 | Handle no received inquiries | User must be logged in | 1. Log in     2. Navigate to 'Inquiries Received' page | N/A | Message indicating no inquiries is   displayed
TC05 | Add a new event | Admin must be logged in | 1. Log in as Admin     2. Navigate to calendar page     3. Select date     4. Add event details     5. Click 'Add Event' | Event details (title, date, time) | Event is added and displayed on   calendar
TC06 | Edit an existing event | Admin must be logged in | 1. Log in as Admin     2. Navigate to calendar page     3. Select date     4. Select event to edit     5. Edit event details     6. Click 'Save' | Event details (title, date, time) | Event is updated and changes are   reflected on calendar
TC07 | Add new information to subject | Admin must be logged in | 1. Log in as Admin     2. Navigate to subject management page     3. Select subject     4. Enter information     5. Click 'Save' | Subject information (text) | Information is saved and displayed   on subject page
TC08 | Edit existing subject information | Admin must be logged in | 1. Log in as Admin     2. Navigate to subject management page     3. Select subject     4. Edit information     5. Click 'Save' | Subject information (text) | Information is updated and displayed   on subject page
TC09 | View personal calendar | User must be logged in and registered for events | 1. Log in     2. Navigate to personal calendar page | N/A | Personal calendar with events is   displayed
TC10 | Filter events in personal calendar | User must be logged in and registered for events | 1. Log in     2. Navigate to personal calendar page     3. Apply filter | Filter criteria | Calendar is updated based on filter
TC11 | Register for an event | User must be logged in and event must be available for registration | 1. Log in     2. Navigate to events page     3. Select event     4. Click 'Register' | N/A | User is registered for the event
TC12 | Handle event registration closure | User must be logged in and event must be available for registration | 1. Log in     2. Navigate to events page     3. Select closed event     4. Click 'Register' | N/A | Message indicating registration is   closed is displayed
TC13 | Cancel event registration | User must be logged in and registered for the event | 1. Log in     2. Navigate to registered events page     3. Select event     4. Click 'Cancel Registration' | N/A | User's registration for the event is   canceled
TC14 | Handle technical issue during cancellation | User must be logged in and registered for the event | 1. Log in     2. Navigate to registered events page     3. Select event     4. Simulate technical issue     5. Click 'Cancel Registration' | N/A | Error message is displayed
TC15 | View personal information | User must be logged in | 1. Log in     2. Navigate to personal information page | N/A | User's personal information is   displayed
TC16 | Update personal information | User must be logged in and viewing personal information | 1. Log in     2. Navigate to personal information page     3. Click 'Edit'     4. Update information     5. Click 'Save' | Updated information | User's personal information is   updated
TC17 | Share personal story | User must be logged in and have permission to post content | 1. Log in     2. Navigate to 'Share Your Story' page     3. Click 'Create New Story'     4. Enter story details     5. Click 'Publish' | Story details | Story is published and available to   community
TC18 | Save story as draft | User must be logged in and have permission to post content | 1. Log in     2. Navigate to 'Share Your Story' page     3. Click 'Create New Story'     4. Enter story details     5. Click 'Save as Draft' | Story details | Story is saved as draft |  
TC19 | Submit new inquiry | User must be logged in | 1. Log in     2. Navigate to inquiries page     3. Click 'Submit New Inquiry'     4. Fill in form     5. Click 'Submit' | Inquiry details | Inquiry is recorded and confirmation   is sent
TC20 | View past inquiries | User must be logged in | 1. Log in     2. Navigate to inquiries page     3. View past inquiries | N/A | List of past inquiries and statuses   is displayed



</body>

</html>
