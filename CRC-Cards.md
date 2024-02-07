## Project Part 2: Preparation

***
|User||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Add Habit|Habit|
|View habit list|DueToday|
|Vie Due Today habit list|HabitEvent|
|View habit event list|FollowDoer|
|Edit their profile||
|Friend List||

***

|AcccountAccess||
|----------------|-------------|
|**Responsibilities**|**Collaborators**|
|UserID, Password|User|
|Sign-up and login feature||
|Current User||
|Logout||
|Change Password||

***

|Habit||
|----------------|-------------|
|**Responsibilities**|**Collaborators**|
|Title(20characters)|User|
|Reason(30characters)||
|Date to start||
|Frequency(weekly,monthly, or annually)||
|Progress(visual indicator)||
|Edit/Delete Habit||

***

|DueToday||
|----------------|-------------|
|**Responsibilities**|**Collaborators**|
|Update DueTodayList|User|
|Calculate and display visual indicators for progress|Habit|
|Calculating method:(Number of Completed HabitEvents)/(Total Number of HabitEvents That Should have been Completed)|HabitEvent|

***

|HabitEvent||
|---------------------------|----------------------|
|**Responsibilities**|**Collaborators**|
|Completed date of the habit|Habit|
|Optional comment of the event up to 20 characters|User|
|Take a photograph from the app|
|Location|
|Edit/Delete HabitEvent|

***

|FollowDoer||
|----------------|-------------|
|**Responsibilities**|**Collaborators**|
|Ability to follow other users|User|
|Ask or deny requests|Habit|
|View habits of other doers who have given permission|
***
***

## Project Part 3: Half-way Checkpoint

***
|LogInActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Take user Email|Sign Up Activity|
|Take user password||

***
|SignUpActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Takes user Name|Sign Up Activity|
|Takes user Email|Personal_info|
|Takes user password||

***
|Personal_info||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Take user name|Sign Up Activity|
|Take user email|ProfileActivity|
|Take user gender||
|Take user age||

***
|ProfileActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Edit user name|Sign Up Activity|
|Edit user email|Personal_info
|Edit user gender||
|Edit user age||

***
|Habit||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Habit title|HabitListAdapter|
|Habit reason|HabitEventsOfHabitActivity|
|Habit content|ShowWeekDaysFragment|
|Habit start Date|ToDoListAdapter|
|Habit frequency||HabitEditActivity|
||HabitDescriptionActivity

***
|HabitDescriptionActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Show habit title|Habit|
|Show habit reason||
|Show habit content||
|Show habit start Date||
|Show habit frequency||


***
|HabitEditActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Edit habit title|Habit|
|Edit habit reason||
|Edit habit content||
|Edit habit start Date||
|Edit habit frequency||


***
|HabitEvent||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Event title|HabitEventEditActivity|
|Event comment|HabitEventListActivity|
|Event location|HabitEventListAdapter|

***
|HabitEventEditActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Edit Event title||
|Edit Event comment||
|Edit Event location||

## Project Part 4: Final Checkpoint

***
|LogInActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Take user Email|Sign Up Activity|
|Take user password||

***
|SignUpActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Takes user Name||
|Takes user Email||
|Takes user password and confirms it||

***
|Personal_info||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Takes user name|Sign Up Activity|
|Takes user email||
|Takes user gender||
|Takes user age||
|Takes user photo||

***
|ProfileActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Edit user name|Sign Up Activity|
|Edit user email|Personal_info
|Edit user gender||
|Edit user age||

***
|Habit||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Takes habit title|HabitListAdapter|
|Takes habit reason|HabitEventsOfHabitActivity|
|Takes habit content|ShowWeekDaysFragment|
|Takes habit start Date|ToDoListAdapter|
|Takes habit frequency|HabitEditActivity|
|Takes if habit is private or public ||HabitDescriptionActivity|
|check if habit has been done or not today||
|Calculate times to check the progression of the habit||
|
***
|HabitDescriptionActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Show habit title|Habit|
|Show habit reason||
|Show habit content||
|Show habit start Date||
|Show habit frequency and frequency type||


***
|HabitEditActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Edit habit title|Habit|
|Edit habit reason||
|Edit habit content||
|Edit habit start Date||
|Edit habit frequency||
|Edit public or private Habit||


***
|HabitEvent||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Event title|HabitEventEditActivity|
|Event comment||
|Event location||
|Event image||

***
|HabitEventEditActivity||
|----------------------|------------------|
|**Responsibilities**|**Collaborators**|
|Edit Event title||
|Edit Event comment||
|Edit Event location||
|Takes image and upload it||