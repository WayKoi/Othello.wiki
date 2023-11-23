## What is Mocking, and when is it used normally? 

Mocking refers to the devlopment of objeccts, which are a mock or clone of real objects; 
In unit testing, Mock are used when the program/function you try to test have a dependency on an external system, such as a database interaction ,or an external service. 

for example, if we to test a function sendInvitation(MailServer mailServer), which draft the email and calls boolean mailServer.send(sender,recipient,cc,body)
you can Mock the mailServer object ,

mock data:
-	

decide when you should mock?
pro:
1. requires less setup
2. no cleanup. Since the updates are not made, you don't need to rollback the changes;
3. no dependencies are required.
4. isolated; Task will still pass, even if db fails; 

con:
less confidence, as you are using a fake environment;


only mock types that you own;
don't mock return value what's being tested; 


create a stub (fake object） of calculator service;