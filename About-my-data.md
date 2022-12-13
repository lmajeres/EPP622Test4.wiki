I'll be mapping my RNASeq data for this project, so before we dive in, this is what my data looks like.

These are stranded, paired-end libraries of bovine muscle tissue RNA. There are 93 samples in total, taken from animals from three previous studies at University of Illinois, with each cohort having a different breed of sire and different conditions, as these animals were raised in different years. Our interest is in how expression of LCORL (in quantity and quality [i.e., different isoform transcripts]), affects lean growth.
To try to balance our data, we previously performed qPCR to quantify relative LCORL expression between samples, and selected the highest and lowest expressors from each cohort.

Three libraries had to be removed from the final sequencing run due to issues with library quality/quantity.

<br>

Here's the final breakdown of samples in this dataset.

Study (A, E, or F), lettering system based on year of study; vs Phenotype (H, L, or W) high, low, or weird expressors (it's a long story)

<div {text-align: center;}>
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/aleaf/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/aleaf/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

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
-->

</head>

<body link="#0563C1" vlink="#954F72">



Study vs Expression | H | L | W
-- | -- | -- | --
A | 15 | 12 | 9
E | 15 | 14 | 0
F | 10 | 10 | 10



</body>

</html>
