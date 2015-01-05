## Create SRM Contest and test it

### a. Load the round contest

1.Run clients/ admin-client/admin.bat (or admin.sh). Uncheck “Use SSL”, login as “heffan/password”.

![admin_client_login](https://cloud.githubusercontent.com/assets/231750/5611719/ea1ba8f0-94ef-11e4-994c-1546d5964a03.png)

2.Go to “Actions”, click “Contest Management”

![action_contest_mgmnt](https://cloud.githubusercontent.com/assets/231750/5611718/ea129152-94ef-11e4-9b87-d3d450f0796b.png) 

3.Add a contest, fill the contest name with “Test Contest”, set the End Date two days after, click “Apply”
 
![add_contest](https://cloud.githubusercontent.com/assets/231750/5611717/e9ffd62a-94ef-11e4-8504-8020d928f6c0.png)

4.Now we can see the “Rounds” button is enabled, so click and add a round, Fill Name, Short Name with anything, for example, “Test Round”, Select Type as “Single Round Match”.
Unless this is specifically necessary for your test, you can leave, Registration Limit and Invitational at default values “1024” and “No”, click “Apply”
 
![add_round](https://cloud.githubusercontent.com/assets/231750/5611713/e9ecf906-94ef-11e4-9da4-7d18c7abb5bd.png)

5.Set the Segments as following, now we must set the value properly:

* Registration Start = {current_time} + 5 minutes
* Registration Length = 5
* Coding Start = {current_time} +15 minutes
* Coding Length = 15 minutes
* Intermission Length = 1 minutes
* Challenge Length = 5 minutes

You can adjust the above three a bit longer according to your situation

Click “OK”
 
![round_segments](https://cloud.githubusercontent.com/assets/231750/5611714/e9eeab48-94ef-11e4-8190-d2bec18cd774.png)

6.Select the problem we created before, click “Assign”, then set the Division with “Division II”
 
![assign](https://cloud.githubusercontent.com/assets/231750/5611716/e9f63e6c-94ef-11e4-8be1-c6c8ff7fd80b.png)

7.Double click the assigned problem and set the point to 250, Difficulty with “Level One”, click “OK”,”OK”

![problem_components](https://cloud.githubusercontent.com/assets/231750/5611715/e9effcc8-94ef-11e4-97fc-a132a17cbd82.png)

8.Click “Languages”, Choose “Select Languages” and check all Languages:
 
![languages](https://cloud.githubusercontent.com/assets/231750/5611712/e9e1d6a2-94ef-11e4-93fc-ee4b1f95474b.png)

9.Now press “Room assignment algorithm”, click “OK” to set room assign algorithm
 
![round_room_assignment](https://cloud.githubusercontent.com/assets/231750/5611711/e9be2e82-94ef-11e4-9d3a-a11089d99999.png)

Other settings (“Survey”, “Questions”, “Languages”, “Event”) can be left untouched, unless you specifically need them for your test match.

Press “OK” once you finished setting up the round. Close all windows (except Admin Tool main window)

Now if you want to adjust the Time Limit or Memory Limit , you must do here before load round contest

10.Now use File -> Load Round Access and select the round you just created. Wait for “Change round successful” message. Press “OK”.

11.Use Run contest -> Before contest -> Load round, click Yes

![set_round_terms](https://cloud.githubusercontent.com/assets/231750/5611709/e97d2a9a-94ef-11e4-849b-f225eff42aae.png)

Don’t close the admin client, it’s important

### b. Compile and test in arena client

1.Run clients/ arena-client/arena.bat (or arena.sh).  login as “twight/password”, open another arena client and login as “Hung/password”, it is used for the challenge test.

 ![arena_client_login](https://cloud.githubusercontent.com/assets/231750/5611866/4ea38070-94f2-11e4-9640-e25531550170.png)


2.If the channel tell us the Registration is now open, we can click “Register”: 
 
![contest_register](https://cloud.githubusercontent.com/assets/231750/5611865/4e970b92-94f2-11e4-8c61-8d6301f77d51.png)

![registration_success](https://cloud.githubusercontent.com/assets/231750/5611864/4e9600b2-94f2-11e4-9dbd-ce9bb8777073.png) 

Don’t forget to register contest as user “Hung” too

3.Just wait about several minutes, the coding phase is start, we can open the problem and coding
  
![enter_room](https://cloud.githubusercontent.com/assets/231750/5611862/4e93967e-94f2-11e4-80bb-cd9bca17c943.png)

If you have already Enter the room, you will see the following user interface
 
![room](https://cloud.githubusercontent.com/assets/231750/5611863/4e93ad30-94f2-11e4-8cc6-2b8eac22f109.png)

4.Check the problem detail

![problem_detail](https://cloud.githubusercontent.com/assets/231750/5611861/4e6814ea-94f2-11e4-95f5-88a76db9a8c7.png)

5.User twight open “250” score problem, paste “test_files/Solution.java”, , Select language with “Java”, click “Compile” and “Test with Example 0”, Test with Example 0:
 
![test](https://cloud.githubusercontent.com/assets/231750/5611860/4e3564a0-94f2-11e4-834e-700720f76c9a.png)

You can adjust the Time limit or Memory limit in mpsqas client and see the result.

The Coding Phase, Challenge Phase, and System Test Phase is also the same by checking the code
