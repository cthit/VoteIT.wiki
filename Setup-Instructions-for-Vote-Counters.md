## GitHub
* Create GitHub account (or sign in).
* Fork the repo.

## Heroku
* Create Heroku account (or sign in).
* Go to https://dashboard.heroku.com/apps
* Create application with a name like
"sektionsmote-2015-12-07".
![](http://f.cl.ly/items/0U1I121Z3i1G073c0o1T/Screen_Shot_2015-12-10_at_16_55_26.png)
* Use Heroku CLI to connect Heroku to the existing forked repo. **DO NOT COMMIT**
* Press Settings, then set config vars `PASSWORD`, `NUM_USERS` and `CODES_PER_USER`.
* Worth noting is that you should add extra 'NUM_USERS', since some of them might get lost in printing. 
![](http://f.cl.ly/items/1k3W2v1y1j2z0R3d3g1W/Screen_Shot_2015-12-10_at_13_32_07.png)
* Deploy the app using Heroku CLI! **Push to the repository to deploy, do not commit.**

## VoteIT
1. Sign in to `/admin` with the password they set during the configuration of the server.
2. Generates [one-time passwords (_OTP_)](https://en.wikipedia.org/wiki/One-time_password) for all intended users.
3. Print and distribute _OTP_:s to users.

### (Optional)
- Check out the rawResults (`Show raw result`) from the previous voting session
- Only available when the voting session has closed

## Also necessary
The Heroku app will time out after 30 minutes of inactivity. This means all codes will become invalid if no one accesses the app. To keep it alive, the following shell script might help (it just requests a page from the server every minute). Run it and **keep it alive** by either not closing the shell, or running it in a screen.

```bash
SERVERNAME="sektionsmote-2015-12-07" # Or whatever name you gave it.
while true; do
    curl -s https://${SERVERNAME}.herokuapp.com/health-check
    sleep 60
done
```

## After all votes are over
* Check the log for suspicions activity eg more deployments
* Destroy the server
* Destroy the forked VoteIT 