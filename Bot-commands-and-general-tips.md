Commands are all things you exclaim to the bot. They all begin with `!`. You can type `!help` anytime on discord to get a similar list as this one.

## For the participant
| Command | What does it do? |
| --- | --- |
| `!join` | Assigned to a team that has the smallest number of members. If multiple such teams exist, one of them is picked at random. |
| `!join teamNumber` like `!join 10` | Assigned to specifically teamNumber
| `!unjoin` | To remove themselves from a team (like if they entered an incorrect teamNumber
| `!p some guess` or `!pounce some guess` | Send the **pounce** "some guess" to the quizmaster along with the person and team number that pounced. Avoid punctuation for the surest results. Do not forget the space after `!p` and the first word of the answer.
| `!b some guess` or `!bounce some guess` | Sends the **bounce** "some guess" to all the teams and the quizmaster. Avoid punctuation for the surest results. Do not forget the space after `!p` and the first word of the answer.
| `!nice` or `!hail` | Tells the quizmaster "nice question"
| `!shout some words` | Sends all teams and the quizmaster the message "some words" 
| `!scores` | A table of the scores. If the number of teams is small, also shows the team members.

All the following commands can be called by a quizmaster. The score commands can also be called by a scorer.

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



***

### Some tips and tricks for the quizmaster
* Discord has a limit of 8MB per attachment. If you can't fit the slides into one PDF, you can `!loadFile` one of them, run through the deck and then upload another and `!loadFile` again.
* Use the commands `!announce message or link` or `!shout multi word message that might have links` to send links to AV files. If they are under 8MB, you could upload them to a channel and right click that message, copy message ID and `!shout the messageID`
* When uploading to the file-upload channel, after clicking the plus button there is a textbox which accepts optional comments. Type `!loadFile` here itself to avoid worrying about the last message in the file-upload channel needing to be a PDF.
* Consider having exactly identical safety slides. The bot can display some time-based stats after every pounce with this.
* If for some weird reason the bot seems to have skipped a slide, use the command `!prev` to go back and send the slide that has been missed. At any point during the quiz, do not use `!n` unless you're really sure that you want to move to the next slide. 
* Underneath every pounce are 4 buttons for +10 (green), -5 (red). 5 (blue) and 0 (the duck). After a button is clicked, an eye appears indicating that the pounce is seen. Scores are handled automatically when a button is clicked.
* There is a channel called points-table which would have the scores of a team and buttons for -5, 0, +1, ...+10. Click on a button to award that score to the team. There is a small delay before the score is affected when the votecount of the button you clicked would be 2 (while everything else is 1). * * This delay is to tell you which button you clicked. The scores will update automatically and the numbers next to the team name have the latest scores.
* Use the command `!cp` or `!pc` to send a notice to all teams that pounces have closed
* At any time (even when the quiz is not started), you can run the command `!archiveAll` to save all team chats into text files in case you want to refer to them later.
* Use the command `!resetRoles` to remove all team roles and `!kickAll` to remove non-quizmasters from the server. Those kicked out will need another invite link to join. 
