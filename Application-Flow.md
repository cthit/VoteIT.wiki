1. _Admin_ signs in to `/admin` with the password they set during configuration of the server.
2. _Admin_ generates [one-time passwords (OTP)](https://en.wikipedia.org/wiki/One-time_password) for all intended users.
3. _Admin_ prints and distribute OTP:s to users.
3. _Admin_ creates a new voting session. (names, number of possible candidates, allow vacant)
4. _User_ opens `/` and selects candidates.
5. _User_ enters their corresponding OTP that they were physically given on a piece of paper.
6. _User_ receives error _(back to step 5)_, or is shown a "Awaiting result"-screen.
7. When all _Users_ have placed their vote, _Admin_ ends the voting session.
8. The result is displayed for everyone that placed a vote.
9. If voting sessions left, go back to step 4.