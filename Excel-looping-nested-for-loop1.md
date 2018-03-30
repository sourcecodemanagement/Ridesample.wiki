Open Excel	${CURDIR}\\..\\Data\\ASR_Regression_Locators.xls	formatting_info=True			
${colcount}=	Get Column Count	${TCName}			
: FOR	${col}	IN RANGE	0	${colcount}	
	${Headername}=	ExcelLibrary.Read Cell Data By Coordinates	${TCName}	${col}	0
	Run Keyword If	'${Headername}'=='${TCName}'	CreateScalarLocator	${TCName}	${col}
	Run Keyword If	'${Headername}'=='${TCName}'	Exit For Loop		