## Github

First login or create a GitHub account, which you can do by pressing the **Sign Up** button at the top right of this page. After you've successfully logged into GitHub, navigate back to [this repository](https://github.com/cthit/VoteIT), and press the **Fork** button at the top right.

![image](https://user-images.githubusercontent.com/46903500/208365681-8217aad2-41cc-402a-b412-0be0e1413b88.png)

In the following dialogue, make sure it says **_Your username_/VoteIt**, and then press "Create Fork" at the bottom of the page.

![image](https://user-images.githubusercontent.com/46903500/208366853-ef9d3ceb-c4db-4e2b-a019-8cf1a03d2316.png)

Make sure you now have a repository at `github.com/*yourUser*/VoteIt`, then proceed to the following step.

## Render

First go to https://render.com/ and press **GET STARTED** at the top right to create an account (or Sign In if you already have one). Create the account with the method of your choosing, and after you login you should see a page that looks like this:

![image](https://user-images.githubusercontent.com/46903500/208368209-19c05e0b-0812-4635-876b-769d52b39c34.png)

If you don't, try to manually go to https://dashboard.render.com/ instead. Afterwards, press the **New** button at the top right of the page, and then **Web Service**.

![image](https://user-images.githubusercontent.com/46903500/208368638-1f4b4024-6e11-450d-975b-d903ec03a63b.png)

You should then see a page that tells you to connect a repo. Press **Connect to GitHub**:

![image](https://user-images.githubusercontent.com/46903500/208369749-fe47257e-20d5-4f45-98b8-c05ecf916a86.png)

In the following dialogue, click on your username, and then press **Only Select Repositories** (unless you want render to be able to access all of your repositories), search for/click on **_Your Username_/VoteIt**, and then press **install** at the bottom of the page.

![image](https://user-images.githubusercontent.com/46903500/208370448-78550728-6824-4c0f-8972-9153db8a6b0f.png)
![image](https://user-images.githubusercontent.com/46903500/208370527-f653ac80-9908-4185-a5bc-ace280844594.png)

You should be redirected to the previous page, but now have **_Your Username_/VoteIT** available to connect. Press connect. ![image](https://user-images.githubusercontent.com/46903500/208371028-4438f79c-d9a8-4d62-acca-cca397f8e73d.png)

At this point you should be brought to a page for deploying the service, that looks something like this:
![image](https://user-images.githubusercontent.com/46903500/227141615-e750c5c4-4a62-4375-b493-50d82ec43442.png)

Update it to look like the following, but change **sektionsmote-year-month-day** to the correct date of the meeting, **for example _sektionsmote-2022-12-08_**.

![image](https://user-images.githubusercontent.com/46903500/227142461-8b87fcdb-d70e-4622-821b-c9fec8038361.png)

Then make sure you use the **Free Option**.

![image](https://user-images.githubusercontent.com/46903500/208372915-4556efc7-da19-471a-aaa9-97be701e8ad7.png)

Go to bottom of the page and then press **_Advanced_**. Inside the advanced options, press **_Add Environment Variable_** at the top 3 times. Then fill in the following information, **_Password_** (the password for the admin page), **_NUM_USERS_** (the number of people that should be able to vote. Should be more than you think you need) and **_CODES_PER_USER_** (the number of codes that should be generated for every user. Should be more than you expect there to be voting sessions).

![image](https://user-images.githubusercontent.com/46903500/208373379-b0e82e46-585a-4345-bf4b-27dbf4de50b9.png)

Then go to the bottom of the page and press **_Create Web Service_**. Which should take you to a page that looks like this:

![image](https://user-images.githubusercontent.com/46903500/208374111-e776bcdc-962b-422a-b376-8618fecb8ed8.png)

Wait for the console (the black box) to print out the following information:

![image](https://user-images.githubusercontent.com/46903500/208374436-1c012305-5609-4397-9b16-db65c44619a0.png)

Specifically the listening at `http://:::*number*` part. Then there should be a link at the top left of the page that leads to your deployment of VoteIT. If the link does not work and gives you an error even after it has started listening, try the following.

### If the link does not work

Press **_Manual Deploy_** then **_Latest Commit_**. This should redeploy the instance, and hopefully work this time.

![image](https://user-images.githubusercontent.com/46903500/208375283-30d397e8-9751-4ab4-8f82-c142d99c6c88.png)

## VoteIT

First sign in to the admin page at `*sektionsmote-year-month-day*.onrender.com/admin`, where **\*sektionsmote-year-month-day\*** is the name you gave to your instance. Can also just press the link at the top left and add `/admin` to the end. Login using the password you added to the Environment Variables previously, then you should be greeted with this screen:

![image](https://user-images.githubusercontent.com/46903500/208376096-1349f5cc-4944-4d93-9701-a42141e0d48c.png)

Press **_Generate and print new codes_** to generate new [one-time passwords (_OTP_)](https://en.wikipedia.org/wiki/One-time_password) for all the intended users. Print and distribute the _OTP_:s to the users at the meeting.

### (Optional)

- Check out the rawResults (`Show raw result`) from the previous voting session
- Only available when the voting session has closed

## Keeping the service alive

Because Render shutdown the service after a certain time of inactivity, and all the codes are kept in memory, it is important that the service is used at regular intervals to not have to keep generating codes because they become invalid. To avoid this, either

1. keep reloading the page once a minute (bad) or
2. use a script to automatically do this (good).

### Linux/Mac

Create a file called `script.sh` and add the following contents:

```sh
SERVERNAME="sektionsmote-year-month-day" # Or whatever name you gave it.
while true; do
    curl -s https://${SERVERNAME}.onrender.com/health-check
    sleep 60
done
```

Then run `chmod -x ./script.sh` to make it executable. Afterwards you should just be able to run it using `./script.sh`. If you get `permission denied` try `chmod 777 ./script.sh` then run the previous command again.

### Windows

Create a file called `script.ps1` and add the following contents:

```ps1
$SERVERNAME = "sektionsmote-year-month-day"  # Or whatever name you gave it.
while ($true) {
  $Response = Invoke-WebRequest -URI "https://$servername.onrender.com/health-check" -Method GET -UseBasicParsing
  Write-Host $Response.Content
  Start-Sleep -Seconds 60
}
```

Save and then right-click the file and press **_Run with powershell_**.

### Shutting down the script

**DO NOT shutdown the script before the meeting is done.** This can be done by closing the window, or pressing `CTRL + C` when the terminal is selected.

## After all votes are over

It could be a good idea, if you're worried, to check the logs for suspicious activity, for example more deployments or other activity.

### Destroying the server

To destroy the server, go back to [dashboard.render.com](https://dashboard.render.com/) press on your service (the one with the name you gave it), then click on settings in the sidebar and go all the way to the bottom and press **_Delete Web Service_** and follow the on-screen instructions.

![image](https://user-images.githubusercontent.com/46903500/208381584-6053780c-2842-4faf-ae4c-69da5d969bca.png)
![image](https://user-images.githubusercontent.com/46903500/208381702-10078edc-2989-4686-a235-dfdaa2fcd0b7.png)
![image](https://user-images.githubusercontent.com/46903500/208381801-8bfaec56-75ae-4df9-aa60-44982d51f61c.png)

### Destroying the fork

Go to `github.com/*yourUser*/VoteIT`, and then press settings scroll all the way down and press **_Delete this repository_** and follow the on-screen instructions.

![image](https://user-images.githubusercontent.com/46903500/208382324-ec2a249a-63d6-4ed6-877f-35b89bbda479.png)
![image](https://user-images.githubusercontent.com/46903500/208382431-f5fb5180-f117-4ef6-abf3-3618756edbcd.png)
