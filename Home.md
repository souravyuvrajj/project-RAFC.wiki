Welcome to the project-RAFC wiki!

**Problem with the present scenario!**

Feedback for teachers is collected from student through papers and then this feedback paper is checked manually. All these tasks require a lot of efforts and resources and also time-consuming. 
If student attendance is less than 75% then the teacher has to manually inform a particular student. To reduce the workload of teachers proposed system is developed. 

**What we developed?** 

Taking feedback from students through the web page for teachers. 
Display the performance graph of each faculty. 
Made attendance procedure online. 
Generation of Attendance Report of individual students using the attendance sheet given by the teacher. 

**Implementation Details**

The project is implemented using MVC framework - Django in this case. Build is done using a continuous integration tool - pybuild and is deployed to AWS after all the builds are checked properly.

**Test Documentation**

The unit test cases were written in python and were checked properly and in case of failures were handled efficiently. The coverage report is 70% till now.

**Tools used**

MVC Framework - Django

Languages - Python, HTML, CSS, Bootstrap

Penetration testing - Arachni(security scanner and penetration testing tool)

Build - pybuild

**Code Coverage**

pip install coverage

coverage run --source='.' manage.py test feedback(basically app or project name to be tested)

coverage report