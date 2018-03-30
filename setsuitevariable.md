Log	column number is ${col}				
${RowCount}=	Get Row Count	${TCName}			
: FOR	${Row}	IN RANGE	0	${RowCount}	
	${ScalarName}=	Read Cell Data By Coordinates	${TCName}	0	${Row}
	${ScalarValue}=	Read Cell Data By Coordinates	${TCName}	1	${Row}
	Set Suite Variable	${${ScalarName}}	${ScalarValue}		