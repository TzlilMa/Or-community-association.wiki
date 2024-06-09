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
TC01 | View list of inquiries | User must be logged in & Admin User Only | 1. Log in     2. Navigate to 'My Inquiries' page 3.view only Inquiries that don’t have   response yet | N/A | List of user's inquiries is   displayed
TC02 | View inquiry details | User must be logged in | 1. Log in     2. Navigate to 'My Inquiries' page     3. Select an inquiry | N/A | Details of the selected inquiry are   displayed
TC03 | View inquiry with responses | User must be logged in | 1. Log in     2. Navigate to 'My Inquiries' page     3. Select an inquiry with responses | N/A | Inquiry details and responses are   displayed
TC04 | Handle no inquiries | User must be logged in | 1. Log in     2. Navigate to 'My Inquiries' page | N/A | Message indicating no inquiries is   displayed
TC05 | Handle technical issue retrieving inquiries | User must be logged in | 1. Simulate technical issue     2. Log in     3. Navigate to 'My Inquiries' page | N/A | Error message is displayed
TC06 | Validate inquiry status | User must be logged in | 1. Log in     2. Navigate to 'My Inquiries' page     3. Verify status of inquiries | N/A | Correct status for each inquiry is   displayed
TC07 | Check inquiry filtering | User must be logged in | 1. Log in     2. Navigate to 'My Inquiries' page     3. Apply filter | N/A | List of inquiries is updated based   on filter criteria
TC08 | Test navigation from inquiry list to details | User must be logged in | 1. Log in     2. Navigate to 'My Inquiries' page     3. Select an inquiry to view details | N/A | Navigation to inquiry details page   is successful
TC09 | Validate inquiry sorting | User must be logged in | 1. Log in     2. Navigate to 'My Inquiries' page     3. Apply sorting | N/A | List of inquiries is sorted based on   criteria
TC10 | Check inquiry pagination | User must be logged in | 1. Log in     2. Navigate to 'My Inquiries' page     3. Navigate through pages of inquiries | N/A | Pagination works correctly, allowing   user to navigate inquiries



</body>

</html>
