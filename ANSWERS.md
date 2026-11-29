# React Quiz Arena: Answers

Name: Denz Matthew Nadal
GitHub username: Denznadal14

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because StrictMode runs effects twice in development. (written after running)
Actually: 2 requests for questions.json appeared in the Network tab. main.jsx wraps the app in StrictMode, which in development runs an effect's setup, then its cleanup, then its setup again, so the fetch ran twice.

P2: B, because the file does not exist, so the catch block sets the error status. (written after running)
Actually: The page showed "Could not load the questions." There is no question.json, so the fetch got a 404, res.ok was false, the code threw an error, and the catch block set the status to error.

P3: C, because the reducer throws on an unknown action type. (written after running)
Actually: The page went blank and the Console showed "Unknown action: strat". The reducer has no case for 'strat', so its default case throws while React renders, and with no error boundary React unmounts the whole app.

P4: A, because only the correct answer earns points and optionClass colours the options. (written after running)
Actually: The points stayed 0 / 120. The wrong option I clicked turned red, the correct one turned green, and the other two faded. The answer action only adds 10 points when the option equals question.answer.

P5: B, because the Next button does not exist yet when the click handler runs. (written after running)
Actually: Next appeared but was not focused, and the Console showed an error about null. The click handler runs before React renders the new state, so nextRef.current was still null.

P6: B, because App stops rendering Timer when the status is finished, and React runs the cleanup on unmount. (written after running)
Actually: When the status becomes finished, App stops rendering <Timer>. React unmounts it and runs the effect's cleanup, which calls clearInterval. The reducer never needs to clear it.

P7: B, because StrictMode's extra setup leaves a second interval running with no cleanup. (written after running)
Actually: The timer lost 2 seconds for every real second, because two intervals were both dispatching tick every second.

P8: B, because every call to a custom hook creates its own useState. (written after running)
Actually: No. Each call to useLocalStorage runs its own useState, so each component has its own separate state. Only the localStorage text is shared.

P9: B, because typing changes the name state, which re-renders Leaderboard on every letter. (written after running)
Actually: 3 "sorting" logs appeared after typing Ana, one per letter. After wrapping the sort in useMemo, typing logged nothing, because scores did not change.

P10: B, because Header outside the provider reads the default value null. (written after running)
Actually: The page went blank and the Console said it cannot destructure difficulty of null. Header was outside the provider, so useContext returned the default value null.

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5: