## Advanced Exercise on Tableau: 
# Recreate the SQL API Project using Tableau

### Duration:
~ 1 day (project work + presentations)

### Main Objective:
- 5-10 minutes presentation
- 1-2 dashboards (optionally incorporated in a Tableau Story)

### Project Descrition:
Import the data in Tableau and recreate the visuals of your project's presentation. You can use whatever feature Tableau offers to tell your story. Prepare a presentation including one or two dashboards.
You can use Tableau Story to create your presenation. The idea is you connect to the AWS server and create dashboards based on your analyse from the previous module. If cannot manage to connect to the server, you can export the data and connect locally. If you would like to use another dataset that we used during the bootcamp please consult your teacher. 

### Optional: Follow your future/other ideas!
You might have had to prioritize your ideas during the project due to the time constraint. Now you have the chance to follow them up and maybe add to your presentation.

## How to connect to your AWS postgres database?
### To connect the AWS:
- open a new workbook
- under to a server click on more and find postgresql
- it will tell you to download the drivers click on that link
- open the page and scroll down and login(sign in on tle right side does not work we do not know why :) )
from the dropdown menu find postgres and it will automatically recognize your computer system properties
download the file

#### Mac
After that you need to copy that `.jar` file into your `Library/Tableau/Drivers`  If there is no Tableau folder inside of the `Library` you need to create it manually (we will do this via terminal)
  
- In your terminal you need to pass the following code<br />
  **to create the folder:** <br />
  `mkdir -p ~/Library/Tableau/Drivers`<br />
  
  **go to the Downloads folder:** <br />
  `cd ~/Downloads`</b>
  
  **move the .jar file from Downloads to the Drivers** <br />
  `mv postgresql-42.7.5.jar ~/Library/Tableau/Drivers/`<br />
  
- if the system does not allow you and says permission denied you need to first give the permission with the following code and repeat the steps above): `sudo chmod -R 755 ~/Library`
  
- restart tableau and connect with the credentials


#### Windows
- C:\Program Files\Tableau\Tableau <version>\drivers
- Replace <version> with the version number of Tableau you're using (e.g., Tableau 2023.1).
- Copy and paste `.jar`  into the drivers folder

