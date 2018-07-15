Welcome to the Furlenco_Assignment wiki!


Run command: gradle boot run

These are the below URL(s) :-

GET

18.222.195.144:9080/students

18.222.195.144:9080/students/1

18.222.195.144:9080/students?pageNumber=0&&pageSize=2

18.222.195.144:9080/students?classes=10&&active=true&&admissionDateBefore=2010&&admissionDateAfter=2010

POST

18.222.195.144:9080/students

	body

	{

	    "name": "Name",

	    "grade": 10,

	    "admissionyear": "2018-12-13"

    }

PATCH

18.222.195.144:9080/students/1

	body

	{

		"grade":8

	}

DELETE

18.222.195.144:9080/students/1
