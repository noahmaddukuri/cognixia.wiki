1. create a GitHub issue for topicsLearned - update the learning in your text file and keep updating the progress

Steps to complete: click Issues -> click New Issue -> enter Training Deliverables as the Title and add learning topics as the comment -> click Submit New Issue -> as new topics are learned, update the progress in the Issue.

2. create private repo and establish the connection to work with private repo

Steps to complete: Go to Repositories -> Click New -> Name the repository privateRepo -> select Private option -> select Add a README file -> Click Create Repository -> In the command line, run ssh -T git@github.com -> run git clone [SSH URL to repo] -> enter passphrase

3. forking; fork my repo make the changes and create a pull request

Steps to complete: Navigate to SukeshAnchan/cognixia and click Fork -> there is now a noahmaddukuri/cognixia-1 repo that represents this -> Open hello.md file -> Click edit -> Make changes to the file -> Click Commit changes -> Click Pull Requests -> Click New Pull Request -> Click Create Pull Request

4. setup upstream branches

Steps to complete: In the command line, navigate to an existing repo -> run git branch [new branch] -> run git switch [new branch] -> run vi README.md -> edit and save the file -> run git add . -> run git commit -m "new branch" -> run git push -u origin [new branch]

5. Demonstrating git fetch and git pull

Git fetch is used to see if there are any changes in the remote repo, but it does not merge them into the local repo, where git pull checks if there are any changes in the remote repo and merges those changes to the local repo.

Concepts Learned in Jenkins:
 - Setting parameters
 - Setting restrictions where the project can be run using labels
 - Integrating with Github using webhooks
 - Downstreams and Upstreams
 - Creating users
 - Setting permissions using project matrix
 - Installing plugins
 - Managing and Assigning Roles