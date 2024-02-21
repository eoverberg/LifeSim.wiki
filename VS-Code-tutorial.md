###  To Clone to VS Code
     Make a folder wherever you want to store the repository.
     Open VS Code.
     Select clone repository on front page.
     Select ‘from git hub’ below search bar at top.
     Select the folder you made earlier.
![](https://github.com/Jed0002/desktop-tutorial/blob/main/Screenshot%202024-02-20%20195114.png)
![](https://github.com/Jed0002/desktop-tutorial/blob/main/Screenshot%202024-02-20%20195134.png)

### To switch branches or create a new branch.
#### You can create a new branch from any other branch.
       In source control repositories tab.
       Select the branch name with the three nodes next to it.
       Select the branch from the search bar.
       Or create a new branch.
![](https://github.com/Jed0002/desktop-tutorial/blob/main/Screenshot%202024-02-20%20195004.png)

### If you don’t see a branch
#### In terminal
 `git fetch --all`<br/>
#### Or in source control tab
     select three dots ...
     expand push/pull
     select fetch
![](https://github.com/Jed0002/desktop-tutorial/blob/main/Screenshot%202024-02-20%20195039.png)

### To save changes
#### In the Source Control tab
	Expand Changes
	Click the + next to changes you want to submit, this stages them
	Write a commit, succinct but informative enough to know what you did at a glance
	Hit the Commit button or the checkmark at the top
	The circle with two arrows should change to an up and down arrow
	Click these arrows to publish to github
![](https://github.com/Jed0002/desktop-tutorial/blob/main/Screenshot%202024-02-20%20194803.png)
![](https://github.com/Jed0002/desktop-tutorial/blob/main/Screenshot%202024-02-20%20194825.png)
![](https://github.com/Jed0002/desktop-tutorial/blob/main/Screenshot%202024-02-20%20194901.png)
![](https://github.com/Jed0002/desktop-tutorial/blob/main/Screenshot%202024-02-20%20194930.png)


### If it says you don’t have permission
	Control panel 
	User accounts
	Manage windows credentials
	Delete github credentials
	
### If it says to update username and email
#### In terminal 
	`Git config --global user.name “your_name”`
	`Git config --global user.email “your@email.com”`
