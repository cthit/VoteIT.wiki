VoteIT uses 55 different characters in creation of the codes.
LengthOfCodes is default 9 characters.

so key complexity  55^9 = 4,605366584×10¹⁵

nbrOfCodesPerUser that is chosen by how many votes is on that meeting.
We can say this number can be maximum 50.

Number of voters in a meeting is maximum 650 how many that is written in itsektion.

so maximum number of real codes is 650*50=32500

so the probability that bruteforce with full knowledge  32500/4,605366584×10¹⁵ = 7.056984369 × 10^-12
The software going in to lock down mode when numberOfinvalidVotes > 50000 [(ref)](https://github.com/cthit/VoteIT/blob/master/app.js#L46)

And you have 50000 tries 7.056984369 × 10^-12 *5000=3.5284921845 × 10^-8

so the probability that the software can get one correct vote through bruteforce is 2.18776879348121 × 10^-8