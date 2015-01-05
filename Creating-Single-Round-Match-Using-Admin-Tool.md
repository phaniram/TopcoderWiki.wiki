6. Create SRM Contest and test it
6.1 Load the round contest
1.	Run clients/ admin-client/admin.bat (or admin.sh). Uncheck “Use SSL”, login as “heffan/password”.
 

2.	Go to “Actions”, click “Contest Management”
 

3.	Add a contest, fill the contest name with “Test Contest”, set the End Date two days after, click “Apply”
 

4.	Now we can see the “Rounds” button is enabled, so click and add a round, Fill Name, Short Name with anything, for example, “Test Round”, Select Type as “Single Round Match”.
Unless this is specifically necessary for your test, you can leave, Registration Limit and Invitational at default values “1024” and “No”, click “Apply”
 

5.	Set the Segments as following, now we must set the value properly:
Registration Start = {current_time} + 5 minues
Registration Length = 5
Coding Start = {current_time} +15 minues
Coding Length = 15 minutes
Intermission Length = 1 minutes
Challenge Length = 5 minutes
You can adjust the above three a bit longer according to your situation
Click “OK”
 

6.	Select the problem we created before, click “Assign”, then set the Division with “Division II”
 

7.	Double click the assigned problem and set the point to 250, Difficulty with “Level One”, click “OK”,”OK”
 


8.	Click “Languages”, Choose “Select Languages” and check all Languages:
 

9.	Now press “Room assignment algorithm”, click “OK” to set room assign algorithm
 

Other settings (“Survey”, “Questions”, “Languages”, “Event”) can be left untouched, unless you specifically need them for your test match.

Press “OK” once you finished setting up the round. Close all windows (except Admin Tool main window)

Now if you want to adjust the Time Limit or Memory Limit , you must do here before load round contest

10.	Now use File -> Load Round Access and select the round you just created. Wait for “Change round successful” message. Press “OK”.

11.	Use Run contest -> Before contest -> Set Round Terms, click OK
 

11. Use Run contest -> Before contest -> Load round, click Yes

Don’t close the admin client, it’s important
6.2 Compile and test in arena client
1.	Run clients/ arena-client/arena.bat (or arena.sh).  login as “twight/password”, open another arena client and login as “Hung/password”, it is used for the challenge test.

 

2.	If the channel tell us the Registration is now open, we can click “Register”: 
 
 

     Don’t forget to register contest as user “Hung” too

3.	Just wait about several minutes, the coding phase is start, we can open the problem and coding
  
If you have already Enter the room, you will see the following user interface
 

4.	Check the problem detail
 
5.	User twight open “250” score problem, paste “test_files/Solution.java”, , Select language with “Java”, click “Compile” and “Test with Example 0”, Test with Example 0:
 

You can adjust the Time limit or Memory limit in mpsqas client and see the result, please refer section 5.4 – 5.8, all the result are same, I will not snapshot again here

The Coding Phase, Challenge Phase, and System Test Phase is also the same by checking the code, so I will not snapshot here again.
