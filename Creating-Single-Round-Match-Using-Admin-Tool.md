Create SRM Contest Using Admin Tool
================
This is a guide to teach you how to create SRM Contests using `Admin Tool`. 

## Creating a contest
1. Run `admin.bat` for Windows or `admin.sh` for Others. Uncheck `Use SSL`, login as **_heffan/password_**.

   ![admin_client_login](https://cloud.githubusercontent.com/assets/231750/5631206/c10d30f4-95ea-11e4-945a-76859d378b38.PNG)

2. Click `"Actions" -> "Contest Management..."` in the menu.Then click `Add` button. 

   ![action_contest_mgmnt](https://cloud.githubusercontent.com/assets/231750/5631203/c0a8ef2c-95ea-11e4-959f-51ca7ecba5f7.PNG)

3. Enter any name on the `Name` field. Then click `Apply`.
 
   ![add_contest](https://cloud.githubusercontent.com/assets/231750/5631204/c0e82606-95ea-11e4-885b-6633db2ed618.PNG)

4. The `Rounds` button will then be enabled, click it to open the `Round Selection` window.  
   Click `Add` and another window will open.  
   On the new window fill the `Name` and `Short Name` fields.  
   Change the `Type` to `Single Round Match`.  
   Unless this is specifically necessary for your test, you can leave, Registration Limit and Invitational at default values `1024` and `No`, and click `Apply`

   ![add_round](https://cloud.githubusercontent.com/assets/231750/5631205/c10a5b7c-95ea-11e4-8055-acaf2fbe5b57.PNG)

5. The other buttons will now be enabled. Click the `Segments` button. On `Round Segments` window:

 1. Change `Registration Start` date and `Coding Start` date.
 2. Set the time for each date.
 3. Change `Registration Length` and `Coding Length`.
 4. Change `Intermission Length` and `Challenge Length`.
 5. Click `OK` button.

 You can adjust the above values according to your situation
 
   ![round_segments](https://cloud.githubusercontent.com/assets/231750/5631211/c141bf2c-95ea-11e4-8c26-f1969446f8e5.PNG)

6. Click the `Problems` button, on the `Round Problem Frame` window:

 1. Select the problem we created before and click the `Assign` button.
 2. Select the `Division`.  
   ![round_problem_set_division](https://cloud.githubusercontent.com/assets/231750/5631210/c11fe5fa-95ea-11e4-8de1-af03818db7c0.PNG)

7. Double click on the assigned problem, another window will open, Change the `Difficulty` and `Points`.

   ![problem_components_change_diff_pnts](https://cloud.githubusercontent.com/assets/231750/5631207/c10f28fa-95ea-11e4-93be-9f0f8affd0cb.PNG)

8. Click `Languages`, Choose `Select Languages` and check all Languages:
 
   ![round_select_languages](https://cloud.githubusercontent.com/assets/231750/5631212/c14218aa-95ea-11e4-9cc5-c3f66ac86094.PNG)

9. Now press `Room assignment algorithm`, click `OK` to set room assign algorithm.
 
   ![round_room_assignment](https://cloud.githubusercontent.com/assets/231750/5631213/c143a8a0-95ea-11e4-8f44-6c5952f44a1a.PNG)

   Other settings (`Survey`, `Questions`, `Languages`, `Event`) can be left untouched, unless you specifically need them for your test match.

   Click `OK` on all the open windows, then close everything until you go back to the Main Window of the app.

   Now if you want to adjust the Time Limit or Memory Limit , you must do here before load round contest

10. Now use File -> Load Round Access and select the round you just created. Wait for `Change round successful` message. Press `OK`.

## Running the contest

1. Click `"File" -> "Load Round access..."` in the menu.
2. Select the newly created contest then click `Select`. A message will appear saying `Change round successful`. Press `OK`.
3. In the main menu, click `"Run contest" -> "Before contest" -> "Set Round Terms..."`. Click `OK`.

   ![set_round_terms](https://cloud.githubusercontent.com/assets/231750/5631215/c14de824-95ea-11e4-85c6-f108d31744df.PNG)

4. Use `"Run contest"` -> `"Before contest"` -> `"Load round"`, click Yes