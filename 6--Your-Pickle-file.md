Once you have created your json file for your meetings module you need to create your pickle file so it can store your credentials information and dont have to authenticate every time you access the module <br>

Before moving the project to your raspberry pi do the next in your computer:<br>

run the create_pickle file<br>

python3 create_pickle.py<br>

your web browser will open, select the calendar you want to access, after that you will get a warning of "app not verified", click in "Advanced configuration" then click in "name of your google service(not safe)", click in allow and in the next windows, if everything worked fine you should get a message "The authentication flow has completed. You may close this window."<br>

your pickle file should be in the credentials folder now
