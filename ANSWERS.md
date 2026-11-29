# React Quiz Arena: Answers

Name: Denz Matthew Nadal
GitHub username: Denznadal14

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: <your letter>, because <your reason>
Actually: Two requests for questions.json appeared in the Network tab. In development, StrictMode in main.jsx runs effects twice (setup, cleanup, setup), so the fetch ran twice.

P2: <your letter>, because <your reason>
Actually: The page showed "Could not load the questions." There is no question.json, so fetch got a 404, res.ok was false, the code threw an error, and the catch block set the status to error.

P3: <your letter>, because <your reason>
Actually: The page went blank and the Console showed "Unknown action: strat". The reducer has no case for 'strat', so the default case throws an error while rendering, and React unmounts the app.

P4: <your letter>, because <your reason>
Actually: The points stayed 0 / 120. The wrong option I clicked turned red, the correct one (JSX that describes the UI) turned green, and the other two faded. The answer action only adds 10 points when the option matches question.answer.

P5: B, because the Next button isn't rendered yet when the click handler runs.
Actually: The Console showed an error about null, and Next did not get focus.
P6:
P7:
P8:
P9:
P10:

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5: