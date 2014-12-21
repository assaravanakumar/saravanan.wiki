Testcase Id	Steps	Test data 1	Action	Object Type	Object value	Expected result	Status	Screenshots
1001	Open the URL	http://hsupt.groupfio.com/opentaps/control/main	Get					
1001	Enter the Standard id	admin	Type	id	login_field	ABC		
1001	Enter the password	groupfioinc	Type	id	password			
1001	enter the tenant	c07fd7	Type	id	loginUrlKey			
1001	Log on to the application		Click	name	commit			
1001	Log out the application		Click	cssSelector	input.decorativeSubmit			
1001	Close the browser		Close					
1001	Open the URL	http://hsupt.groupfio.com/opentaps/control/main	Get					
1001	Enter the Standard id	groupfio	Type	id	login_field			
1001	Enter the password	fioindia	Type	id	password			
1001	enter the tenant	c07fd7	Type	id	loginUrlKey			
1001	Log on to the application		Click	name	commit			
1001	Log out the application		Click	cssSelector	input.decorativeSubmit			
1001	Close the browser		Close					



Test Suite Id	Suite Name	Test case Id	Is Execute ?
1002010	Login Script with valid info	1001	N
1002011	Login Script with invalid info	1002	Y
