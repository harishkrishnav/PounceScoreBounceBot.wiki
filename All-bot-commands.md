Commands are all things you exclaim to the bot. They all begin with `!`. You can type `!help` anytime on discord to get a similar list as this one.

## For the participant
| Command | What does it do? |
| --- | --- |
| `!join` | Assigned to a team that has the smallest number of members. If multiple such teams exist, one of them is picked at random. |
| `!join teamNumber` like `!join 10` | Assigned to specifically teamNumber
| `!unjoin` | To remove themselves from a team (like if they entered an incorrect teamNumber)
| `!p some guess` or `!pounce some guess` | Send the **pounce** "some guess" to the quizmaster along with the person and team number that pounced. Avoid punctuation for the surest results. Do not forget the space after `!p` and the first word of the answer.
| `!b some guess` or `!bounce some guess` | Sends the **bounce** "some guess" to all the teams and the quizmaster. Avoid punctuation for the surest results. Do not forget the space after `!p` and the first word of the answer.
| `!nice` or `!hail` | Tells the quizmaster "nice question"
| `!shout some words` | Sends all teams and the quizmaster the message "some words" 
| `!scores` | A table of the scores. If the number of teams is small, also shows the team members.

**All the following commands can be called by a quizmaster. The score commands can also be called by a scorer.**

## For the quizmaster
| Command | What does it do? |
| --- | --- |
| `!startQuiz numberOfTeams` like `!startQuiz 8` | Start a quiz with 8 teams. It would clear all channels and reset scores to 0 by default. Does not affect any team member roles. |
| `!stopQuiz` | Clears channels, deletes files, displays the final scores and saves the scores and participants in text files
| `!loadFile` | Looks at **the last message** in the file-upload channel and if it has a PDF, loads the file.
| `!turnOffAutoSplit` | if the bot has identified the wrong slide as a safety slide
| `!n` | Upload the next slide to the slides-and-media channel and send a copy of it to all the participating teams, the qm-control-panel channel, and score channels. Can not be undone
| `!prev` | In case of a freak incident when a past slide isn't sent properly to go back one slide and send it
| `!announce some words` | Sends all teams an announcement message with "some words" 
| `!cp` or `!pc` | Announce to all teams that pounce has closed

## For the scorer
| Command | What does it do? |
| --- | --- |
| `!s points list of teams` like `!s -5 t3 t5` | Adds points (could be negative) to all the teams in the list. Teams are always space separated and have the prefix t followed by the number (like `t9 t12`). Changes are reflected in scores.txt and the points-table channel |
| `!plus points list of teams` like `!plus 5 t2 t10 t12` | Same as above. In this example, adds 5 points to team2, team10, and team12
| `!minus points list of teams` like `!minus 5 t2` | Similar to the above but subtracts. In this example, 5 points is deducted from team2
| `!resetScores` | All scores reset to 0
| `!scoretable` | Refills the points-table messages with the latest scores. Needed if the entire thing did not load correctly


## For the admin
| Command | What does it do? |
| --- | --- |
| `!clearAllChannels` | Clears all team channels and quiz-related channels |
| `!clearThis` | Clears all messages in the channel it is called. Unlike above, can be used to clear the general channel.
| `!resetRoles` | Unassigns everyone with a team role from the team. Roles like quizmaster and scorer are unaffected.
| `!kickAll` | Kicks everyone who is not a quizmaster or admin from the server 
| `!archiveAll` | All team chats are saved in separate .txt files. Can be called anytime even when the quiz is not on.

