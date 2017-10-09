# Welcome to the Sunrise wiki!

Sunrise is a free schedule and to-do program written in `python` and `pyqt`.

![](https://s5.postimg.org/i441ecmpz/Screenshot_2017-10-09_16-52-18.png)

---
# Features
* **Task tracking**
    * With this feature you can track your task and know exactly, when you started the task.
    * At what time you stopped and coming back again.
    * At what time you completed the task.
    * At what time the task has been created, modified or deleted.
    * Let's say we have 30 minutes of reading, Just we say we want to start doing task
and after 30 minutes the program will give you a message.
* **Task flexibility**
    * Not any task we know the exact duration for it, for that reason 
We can create a task with no duration.
    * And we can track the elapsed time of this task later on.
    * Also we can completed task outside (when this application is closed), for that reason we can tell the program that we complete that task at time.
* **Task sorting**
    *  With this feature we can sort our task based on, *duration*, *elapsed time*
*remaining time* and the *task name*.
    * Reverse sorting.
* **Task analysis**
    * At the end of the day or any time we can get a statistical table based on month or day.
    * How many tasks have been created for that day/month.
    * How many tasks have completed for that day/month.
    * How many tasks have been deleted forthat day/month.
    * Colorful statistical table, and the color can be changed from the preferences.
    * A beautiful chart show the progress of that month or that year.
    * Score Points system, to motivate you.
* **Task history**
    * Let's say that we want to go to the past 2 months, and what is the name of the task that has been completed, uncompleted or deleted.
* **Smart completed task**
    * Let's say that you create a task with no duration, then after 45 minutes you stopped, but you didn't tell the program that you completed it, but you didn't come back for that reason tomorrow this task will be added automatically to the completed list.
* **Auto complete task**
    * You don't have to retype your old tasks, just hitting the first letter or word, and the task will be written for you.
* **Task copier**
    * Same task for different days, you use the copy option and copy your task to any place.
* **Task revive**
    * Let's say that we create a task, and we complete it, but later we want to do it again.
    * For that reason we can revive a task and extend the duration.
---
# How To

## Create a new task
To create a task we can either press `Alt+a` or click the add task button.
And we will get this window

![](https://s5.postimg.org/dtkblqqrr/Screenshot_2017-10-09_16-31-56.png)

* You can set/unset the duration of the task, you can't add a duplicate task.
* You can create the task for a different day.
* You set your favorite font and set the remember last font option to save your font choice

---
## Copy a task
To copy a task you have to select a task first, then either by pressing `Alt+c` or clicking the copy task button.
And we will get this window.

![](https://s5.postimg.org/bg7frqg2f/Screenshot_2017-10-09_17-48-34.png)

* We select the destination date and add it to the list.
* Select the method oc copying if the task exists.
* Skip it as the name suggest, it will skip the task and drop it
* Overwrite it, will delete any information like created time or modified time ...etc.
* Then just hit the start button and **Voilà**.

---
## Edit a task
To edit a task you have to select a task first, then either by pressing `Alt+e`, double clicking it or clicking the edit task button.

**You can change only the task name or the duration**

![](https://s5.postimg.org/5f9qu9o6v/Screenshot_2017-10-09_17-31-43.png)

---
## Remove a task
To remove a task you have to select it first, then either by pressing the `del` key, `Alt+d` or clicking the delete task button

---
## Reset the database
**USE IT AT YOUR OWN RISK**
Reseting the database will delete everything, all the tasks, history, Auto complete task list.

---
## Start doing a task
You have to select a task first, then either by pressing `space` key, `Alt+s` or clicing the start doing task button.

---
## Stop doing a task
You can either by pressing `space` key, `Alt+t` or clicking the stop doing task button.

---
## Complete a task
### Task with a duration
* #### Task completed outside
    * If the task has been completed outside (the application is closed)
    * Or we need to do is to press `Alt+i` or clicking I completed outside button.
    * And you will get this window

    ![](https://s5.postimg.org/o8vjrm9nr/Screenshot_2017-10-09_18-11-14.png)
    
    * We set the start time and complete time
    * If we have notes we can add them, and we click accept.

* #### Task completed inside
    * After the duration of the task has been passed, you will get a message telling you that your task has been completed, and you can enter notes if you have.
    
    ![](https://s5.postimg.org/af772meif/Screenshot_2017-10-09_18-15-10.png)

### Task with no duration
* #### Task completed outside
    * If the task has been completed outside (the application is closed)
    * Or we need to do is to press `Alt+i` or clicking I completed outside button.
    * And you will get this window
    
    ![](https://s5.postimg.org/o8vjrm9nr/Screenshot_2017-10-09_18-11-14.png)
    
    * We set the start time and complete time
    * If we have notes we can add them, and we click accept.

* #### Task completed inside
    * We can either by pressing `Ctrl+space`, `Alt+f` or clicking the I finished it button.
    * We will get this window if we want to enter some notes.

    ![](https://s5.postimg.org/af772meif/Screenshot_2017-10-09_18-15-10.png)
    
    * Also we can just leave the task, and tomorrow will be moved automatically to the completed task list (it must has an elapsed time).

---
## Revive a task
To revive a task we have first to show the completed task table from the preferences window

![](https://s5.postimg.org/m4b6qrd8n/Screenshot_2017-10-09_18-26-06.png)

* Then we can double click the task from the **completed task table.**
* Then just extend the duration if it has a duration or just start doing the task if it has no duration
* Reviving a task will add 1 minutes to the duration automatically if the task has a duration.

---
# Score point algorithm
For every created task we get **-50 pt**, even if we delete a task we get that **-50 pt**.
But let's say that we create a task but it was a mistake, for that reason you have **30 seconds** to delete the task without getting the **-50 pt**, if the **30 seconds** has passed your task will be saved as a deleted task, and you will get the **-50 pt**.

For Every minute elapsed you get **+5 pt**, but if you complete the task it will be doubled.
Let's say we added a task.
So now we have **-50 pt** we passed **2 minutes** on the task, so our score now is **-40 pt**.
If we delete the task it will return to **-50 pt**

Now let's say we have completed that task, so the **10 pt** will become **20 pt** so it's **-30 pt**.
but with that we will get **+100 pt** so it will become **70 pt**.