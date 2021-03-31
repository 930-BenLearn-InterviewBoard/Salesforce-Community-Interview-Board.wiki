# Initializing the local project.
1. Go to the directory where you want your project directory to be created.
2. Use the SFDX: Create Project with Manifest command
   * An empty project is fine since all the code is on the GitHub repository
3. In a terminal window, enter the repository folder and use the git init command to create the local repository
4. Navigate to the GitHub repository and click the 'Code' button to copy the URL for the repo.
5. Continue using terminal and use the git remote add origin and paste <paste URL from step 4>
6. Use the git fetch origin command
7. Use the git checkout <branch> command to move into the code base and watch your VScode download the branch.
* The most up to date branch is packaging.

# Deploying to an org
1. Clone repo down to local. (use the VS code button on the welcome screen)
2. Create new playground, get login info
3. Authorize the playground with VS code. (copy down the admin email!)
4. Switch to the <branch>. (already done if you followed the above!)
5. Change email to your admin email for the playground in interview-board-administration/main/default/sites/Interview_Board.site-meta.xml
   * SiteGuest & SiteAdmin
6. Save changes.
7. In the playground, enable digital experiences/communities. (the domain name doesn't matter.)
8. Create a new digital experience/site.
   * Use the "Build Your Own" template. (NOT the "Build your own (LWR)")
   * Make sure to put something in the URL!!
   * The site name must NOT be "InterviewBoard"
9. Enable dev hub in the org (if not using a scratch org)
10. Use the right-click menu to deploy source from manifest to the playground.    (DO NOT use sfdx force:source:push -f to push to the scratch org)
   * Or you can use sfdx force:source:deploy -x .\manifest\package.xml
11. If deployed unsuccessfully, make sure you look at problems below.
12. When you deployed successfully, go to "All Sites" in Setup, open the "Interview Board" Builder, and publish the page on the top right. (If you don't do this, the Interview Force App will not work).

   Alternative steps:
   2&3) create scratch org
      
# Problems?
   Deployment: some people have to use SOAP instead of rest API. If you are having problems deploying (ie getting html responses), try:
   in VS code terminal, write:
   sfdx config:set restDeploy=false

   Make sure you didn't miss step 5 or step 8.

   If you change metadata files in ways that you weren't supposed to, you may get weird errors like Network is PicassoNetwork and is not ChatterPicassoNetwork.
