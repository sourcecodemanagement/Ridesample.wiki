#Entering first and last name			
Wait Until Element Is Visible	//input[@input-label="Given name"]	30	
Input Text	//input[@input-label="Given name"]	${Given Name}	
Wait Until Element Is Visible	//*[@input-label="Last name"]	30	
Input Text	//*[@input-label="Last name"]	${LastName}	
Sleep	2		
#Send	{TAB}		
#Send	{ENTER}		
Wait Until Element Is Visible	//*[@is-review ="::NameCtrl.isReview()"]//*[contains(text(),'Next')]	30	
Click Element	//*[@is-review ="::NameCtrl.isReview()"]//*[contains(text(),'Next')]		
			