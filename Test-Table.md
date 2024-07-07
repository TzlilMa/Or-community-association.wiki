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


<table>
  <thead>
    <tr>
      <th>Test ID</th>
      <th>Test Description</th>
      <th>Precondition</th>
      <th>Test Steps</th>
      <th>Test Data (Inputs)</th>
      <th>Expected Results</th>
      <th>Actual Results</th>
      <th>Pass/Fail</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>View list of inquiries</td>
      <td>Admin must be logged in</td>
      <td>
        1. Log in as admin<br>
        2. Navigate to 'My Inquiries' page.<br>
        3. view inquiries without response.
      </td>
      <td>User must sent inquiry</td>
      <td>List of user's inquiries is displayed</td>
      <td>List of user's inquiries is displayed correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>2</td>
      <td>View inquiry details</td>
      <td>Admin must be logged in</td>
      <td>
        1. Log in as admin<br>
        2. Navigate to 'My Inquiries' page<br>
        3. Select an inquiry
      </td>
      <td></td>
      <td>Details of the selected inquiry are displayed</td>
      <td>Details of the selected inquiry are displayed correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>3</td>
      <td>Respond to an inquiry</td>
      <td>Admin must be logged in</td>
      <td>
        1. Log in as admin<br>
        2. Navigate to 'Inquiries Received' page<br>
        3. Select an inquiry<br>
        4. Enter response<br>
        5. Click 'Submit Response'
      </td>
      <td>Response</td>
      <td>Response is saved and inquiry status is updated, and the sender receive the response.</td>
      <td>Response is saved and inquiry status is updated correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>4</td>
      <td>Add a new event</td>
      <td>Admin must be logged in</td>
      <td>
        1. Log in as Admin<br>
        2. Navigate to calendar page<br>
        3. Select date<br>
        4. Add event details<br>
        5. Click 'Add Event'
      </td>
      <td>Event details (title, date, time, description, location)</td>
      <td>Event is added and displayed on calendar</td>
      <td>Event is added and displayed on calendar correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>5</td>
      <td>Edit an existing event</td>
      <td>Admin must be logged in</td>
      <td>
        1. Log in as Admin<br>
        2. Navigate to calendar page<br>
        3. Select date<br>
        4. Select event to edit<br>
        5. Edit event details<br>
        6. Click 'Save'
      </td>
      <td>Event details (title, date, time, description, location)</td>
      <td>Event is updated and changes are reflected on calendar</td>
      <td>Event is updated and changes are reflected on calendar correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>6</td>
      <td>Add new information to subject</td>
      <td>Admin must be logged in</td>
      <td>
        1. Log in as Admin<br>
        2. Navigate to subject management page<br>
        3. Select subject<br>
        4. Enter information<br>
        5. Click 'Save'
      </td>
      <td>Subject information</td>
      <td>Information is saved and displayed on subject page</td>
      <td>Information is saved and displayed on subject page correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>7</td>
      <td>Edit existing subject information</td>
      <td>Admin must be logged in</td>
      <td>
        1. Log in as Admin<br>
        2. Navigate to subject management page<br>
        3. Select subject<br>
        4. Edit information<br>
        5. Click 'Save'
      </td>
      <td>Subject information</td>
      <td>Information is updated and displayed on subject page</td>
      <td>Information is updated and displayed on subject page correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>8</td>
      <td>View personal calendar</td>
      <td>User must be logged in</td>
      <td>
        1. Log in<br>
        2. Navigate to personal calendar page
      </td>
      <td></td>
      <td>Personal calendar with events is displayed</td>
      <td>Personal calendar with events is displayed correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>9</td>
      <td>Register for an event</td>
      <td>User must be logged in and event must be available for registration</td>
      <td>
        1. Log in<br>
        2. Navigate to events page<br>
        3. Select event<br>
        4. Click 'Register'
      </td>
      <td></td>
      <td>User is registered for the event</td>
      <td>User is registered for the event correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>11</td>
      <td>Register for an event</td>
      <td>User must be logged in and event must be available for registration</td>
      <td>
        1. Log in<br>
        2. Navigate to events page<br>
        3. Select event<br>
        4. Click 'Register'
      </td>
      <td></td>
      <td>User is registered for the event and a message will be sent of success, after the registration the event will be on the user's personal calendar</td>
      <td>User is registered for the event and a message is sent of success, after the registration the event is on the user's personal calendar</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>12</td>
      <td>Cancel event registration</td>
      <td>User must be logged in and registered for the event</td>
      <td>
        1. Log in<br>
        2. Navigate to personal calendar<br>
        3. Select event<br>
        4. Click 'Cancel Registration'
      </td>
      <td></td>
      <td>User's registration for the event is canceled, a message will be sent to the user and the event won't be on their personal calendar</td>
      <td>User's registration for the event is canceled, a message is sent to the user and the event is removed from their personal calendar</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>13</td>
      <td>View personal information</td>
      <td>User must be logged in</td>
      <td>
        1. Log in<br>
        2. Navigate to personal information page
      </td>
      <td></td>
      <td>User's personal information is displayed</td>
      <td>User's personal information is displayed correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>14</td>
      <td>Update personal information</td>
      <td>User must be logged in and viewing personal information</td>
      <td>
        1. Log in<br>
        2. Navigate to personal information page<br>
        3. Click 'Edit'<br>
        4. Update information<br>
        5. Click 'Save'
      </td>
      <td>Updated information</td>
      <td>User's personal information is updated and added to database</td>
      <td>User's personal information is updated and added to database correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>15</td>
      <td>Share personal story</td>
      <td>User must be logged in and chose to share the personal story</td>
      <td>
        1. Log in<br>
        2. Navigate to 'Personal Information' page<br>
        3. Enter story details<br>
        4. Click 'Publish'
      </td>
      <td>Story details</td>
      <td>Story is published and available to the community in the story page</td>
      <td>Story is published and available to the community in the story page correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>16</td>
      <td>Submit new inquiry</td>
      <td>User must be logged in</td>
      <td>
        1. Log in<br>
        2. Navigate to inquiries page<br>
        3. Click 'Submit New Inquiry' and select inquiry subject<br>
        4. Fill in form<br>
        5. Click 'Submit'
      </td>
      <td>Inquiry details and inquiry subject</td>
      <td>Inquiry is recorded and confirmation is sent</td>
      <td>Inquiry is recorded and confirmation is sent correctly</td>
      <td>Pass</td>
    </tr>
    <tr>
      <td>17</td>
      <td>View past inquiries</td>
      <td>User must be logged in</td>
      <td>
        1. Log in<br>
        2. Navigate to inquiries page<br>
        3. View past inquiries
      </td>
      <td></td>
      <td>List of past inquiries and statuses is displayed. Only inquiries of the last 3 months</td>
      <td>List of past inquiries and statuses is displayed correctly. Only inquiries of the last 3 months are shown</td>
      <td>Pass</td>
    </tr>
  </tbody>
</table>

</body>
</html>
