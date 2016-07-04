Welcome to the Database-Service wiki!
# Database-Service

This layer communicates directly with the local database (SQLite DB)

WSDL location: https://secure-waters-14580.herokuapp.com/ws/people?wsdl

# Supported Operations
**Operation name for WSDL and Functions**
* readPerson - readPerson(int id)
* updatePerson - updateP(Person person)
* readAllLifeStatus - getAllLifeStatus()
* readLifeStatus - readLifeStatus(int id2)
* updateLifeStatus - updateLs(LifeStatus ls)
* readAllGoals - getAllGoals()
* readGoal - readGoal(int id3)
* updateGoal - updateG(Goals g)

# Example usage of readGoal

`<soap:Envelope
xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
soap:encodingStyle="http://www.w3.org/2001/12/soap-encoding">
<soap:Body xmlns:m="http://ws.soap.assignment.introsde/">
<m:readGoal>
<goalId>1</goalId>
</m:readGoal>
</soap:Body>
</soap:Envelope>`

