##  Welcome to the ParcelChecker wiki!
This plugin is only prepared for the over 2500 of Government & Licensed surveyors that there are practicing to prepare cadastral plan in Sri Lanka. So this plugin would help them to prepare high-quality plan for the Survey Department expected to buil up there [Land Information System](http://www.it.survey.gov.lk/nsdi/lis/index_cad.php).
##  ****How prepare the DXF file to use in ParcelChecker ****
## Conditions must be followed while prepare the DXF file
- Data content compulsorily compatible to the DSR layers Circular’s  
- DXF Drawing must be named with plan Number (E.g. 82001204 for cadaster). 
- Don’t use circles to show points in the plan. 
- Don’t use multiline text. 
- Data containing as blocks & insert must be remove or explode. 
- Every lots must be closed if there is a lotclose dot, please close the polygon using 	      
   “VIR- LOTCLOSE” layer.
-	Every sections of your plan must be deleted

While preparing the DXF for this task, the following step is the one and only extra step the surveyor should be done as extra work beside the digital data preparation chapters in DSR.
- Create a new layer named “LOTNO”. Copy all the lot numbers in “TEXT-lOT" layer to “LOTNO” layer.
- Move the lot numbers in the "LOTNO" layer into the inside of the relevant lot that is display using arrows. 
- Origin of every lot numbers in the “LOTNO” layer must be within its own perimeter 
  (By scaling the lot numbers can make smaller). 
- Each and every single lot, should only contain one lot number in LOTNO layer but the duplication of the same lot number is allowed. 








How to prepare TL for data processing
Go to the TL data management in the survey department web site and download the relevant TL. The downloaded TL file would be shown as “download.xls” and then open it and save as “plan name with.xlsx” format. (Ex. 82001204.xlsx)
