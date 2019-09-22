##  Welcome to the ParcelChecker wiki!
This plugin is only prepared for the over 2500 of Government & Licensed surveyors that there are practicing to prepare cadastral plan in Sri Lanka. So this plugin would help them to prepare high-quality plan for the Survey Department expected to buil up there [Land Information System](http://www.it.survey.gov.lk/nsdi/lis/index_cad.php).
##How prepare the DXF file to use in ParcelChecker 
### Conditions must be followed while prepare the DXF file
- Data content compulsorily compatible to the DSR(Department Survey Regulation) layers Circular’s  
- DXF Drawing must be named with plan Number (E.g. 82001204sh001 for cadaster). 
- Don’t use circles to show points in the plan. 
- Don’t use multiline text. 
- Data containing as blocks & insert must be remove or explode. 
- Every lots must be closed.If there is a lotclose dot, please close the polygon using 	      
   “VIR-CLOSELINE” layer.
- Above rules must be apply for the sections of the plan if exist.

While preparing the DXF for this task, the following step is the one and only extra step the surveyor should be done as extra work beside the digital data preparation chapters in DSR.
- Create a new layer named “LOTNO”. Copy all the lot numbers in “TEXT-lOT" layer to “LOTNO” layer.
- Move the lot numbers in the "LOTNO" layer into the inside of the relevant lot that is display using arrows. 
- Origin of every lot numbers in the “LOTNO” layer must be within its own perimeter 
  (By scaling the lot numbers can make smaller). 
- Each and every single lot, should only contain one lot number in LOTNO layer but the duplication of the same lot number is allowed. 
![Example for how to place lot number in "LOTNO" layer](https://drive.google.com/file/d/1JHHJoRYVr4b5SOV2htvdjrBaz5u_MAiQ/view?usp=sharing)
![](https://www.google.lk/imgres?imgurl=https%3A%2F%2Fwww.alevelapi.com%2Fwp-content%2Fuploads%2F2019%2F02%2F2018-AL-ICT-MARKING-SCHEME-SINHALA-ENGLISH-MEDIUM-AlevelApi.-com-JPG.jpg&imgrefurl=https%3A%2F%2Fwww.alevelapi.com%2Fict-marking-schemes%2F2018-al-ict-marking-scheme-sinhala-medium%2F&docid=fg04TToLF6dq7M&tbnid=YTxJuO2xYIqkvM%3A&vet=10ahUKEwjg5PfnxeTkAhXB7XMBHcsnDnAQMwhqKA4wDg..i&w=6400&h=3600&safe=active&bih=511&biw=1284&q=sinhala%20to%20english&ved=0ahUKEwjg5PfnxeTkAhXB7XMBHcsnDnAQMwhqKA4wDg&iact=mrc&uact=8)






