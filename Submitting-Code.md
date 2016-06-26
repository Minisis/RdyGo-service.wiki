In order to get a code change into Rdygo-service it needs to be merged into the master branch. Please don't ever push straight into master! You should submit a Pull Request to the team. don't ever merge it yourself.

1. Sync to the latest code in master to make sure your up to date.
```
git checkout master
git pull origin master
```
2. Create a new branch for your changes. I recommend creating a new branch for each change you want to make. Branches are easy and cheap in git.
```
git branch <branch name>
git checkout <branch name>
```
or
```
git checkout -b <branch name>
```
3. Make all the changes you need and commit them.
```
git add .
git commit -m "<commit message>"
```
4. Push your changes to the github repo. 
```
git push origin <branch name>
```
or
```
git push origin HEAD
```
if you are in the branch you want 
to push to the repo

5. Create a pull request. Go to [Rdygo](https://github.com/Minisis/RdyGo-service) and there should be a button near the top to create a pull request from your recently push branch. Add a good description with details about the change and subm
it the pull request.
6. Your PR will automatically be announced on the Rdygo-devs 
Chat room (hipchat) 
7. The review will review, merge and delete your branch from the github repro. Then your code is in master and will be deployed to the test environment shortly [rdygo-service](http://service-rdygo.rhcloud.com/hello). Congratulations!