## GitHub
* Create GitHub account (or sign in).
* Fork the repo.

## Heroku
* Create Heroku account (or sign in).
* Create application with a name like
"sektionsmote-2015-12-07".
![](http://f.cl.ly/items/0U1I121Z3i1G073c0o1T/Screen_Shot_2015-12-10_at_16_55_26.png)
* Connect Heroku account with GitHub and find the forked repo.
* Set environment variables `PASSWORD`, `NUM_USERS` and `CODES_PER_USER`.
![](http://f.cl.ly/items/2n1v3i453i3g2O323R1J/Screen%20Shot%202015-12-10%20at%2013.32.07.png)
* Deploy the app!

## VoteIT
1. Sign in to `/admin` with the password they set during configuration of the server.
2. Generates [one-time passwords (_OTP_)](https://en.wikipedia.org/wiki/One-time_password) for all intended users.
3. Print and distribute _OTP_:s to users.

## After all votes are over
* Check the log for suspicions activity eg more deployments
* Destroy the server
* Destroy the forked VoteIT 