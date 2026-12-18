Perform MongoDB Queries using use, create, show, drop and insert method

A 1. Create a new database named “Darshan”.
==> use Darshan

A 2. List all the databases.
==>show databases

A 3. Display the name of current (selected) database.
==>db

A 4. Select “DIET” database.
==>use DIET

A 5. Create a collection named “Department” in the “Darshan” database. (Using
createCollection)
==>db.createCollection('Department')

A 6. List all the collections in the “Darshan” database.
==>show collections

A 7. Insert one document into “Department” collection. (using insertOne) 8. (Dname: ’CE’, HOD: ’Patel’)
==>db.Department.insertOne({Dname: 'CE', HOD: 'Patel'})

A 9. Insert two documents into “Department” collection. (using insertMany)

10. (Dname:’IT’, HOD: ’Shah’
11. Dname:’ICT’, HOD: ’Mehta’)
    ==>db.Department.insertMany([{Dname:'IT', HOD: 'Shah'},{Dname:'ICT', HOD: 'Mehta'}])

A 12. Display all the documents of “Department” collection.
==>db.Department.find()

A 13. Change the name of “Department” collection to “DeptDetail”.
==>db.Department.renameCollection('DeptDetail')

A 14. Check whether “DeptDetail” collection exists or not. (using getCollectionNames)
==>db.getCollectionNames()

A 15. Drop a collection named “DeptDetail” from the “Darshan” database.
==>db.DeptDetail.drop()

A 16. Drop the “Darshan” database.
==>use Darshan
db.dropDatabase()

A 17. Create a collection named “Student” collection with one documents in the “Darshan”
database. (Using insertOne) (Note: Student collection does not exist in Darshan database).
(Fields are Rno, Name, City, Age, Gender, MobileNo) Insert your own data.
use Darshan
==>db.Student.insertOne({Rno:133 , Name:'Khushali' , City:'Tankara' , Age:18 ,
Gender:'Female' , MobileNo:1234567890})

A 18. Insert three documents into “Student” collection in the “Darshan” database. (Using
insertMany).
(Fields are Rno, Name, City, Age, Gender, MobileNo) Insert your three friend’s data.
==>db.Student.insertMany([{Rno:134 , Name:'Hetvi' , City:'Rajkot' , Age:18 , Gender:'Female' ,
MobileNo:1234567890},
{Rno:135 , Name:'Diya' , City:'Dhrol' , Age:18 , Gender:'Female' , MobileNo:1234567890}])

B 19. Create a new database named “Computer”. (using UI)
B 20. Create a collection named “Faculty” in the “Computer” database. (using UI)
B 21. Insert a below documents into “Faculty” collection. (using UI)
Faculty
FID FNAME BNAME SALARY JDATE
1 ANIL CE 10000 1-3-95
2 SUNIL CE 50000 4-1-96
3 MEHUL IT 35000 17-11-95
4 MADHURI IT 12000 17-12-95
5 PRMOD CE 30000 27-3-96
6 SANDIP CE 20000 31-3-96
7 SHIVANI CE 10000 5-9-95
8 KRANTI IT 50000 2-7-95

B 22. Display all the documents of “Faculty” collection. (using UI)
B 23. Drop the “Faculty” collection from the “Computer” database. (using UI)
B 24. Drop the “Computer” database. (using UI)
