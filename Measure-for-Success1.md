### Link to Measure for Success document
[Measure for Success](https://docs.google.com/document/d/15Zh13G0dxXBtYUNv8j4ofjc_Mx9WSQzVRe4p3ve7qZQ/edit?usp=sharing)

## Objectives and Key Results

1 | Objectives and Key Results (OKRs) | Notes | Score
| --- | --- | --- | --- |
O | **Create dictionary/lexicon for an Indigenous language, and train model to teach the words with AI** | Idea formulated by Adam. Much earlier stage than the Greek interface as of 5/5/26. | 0.3 🟡 |
KR1 | Research specific language to determine one for which it is feasible to create such a dictionary (based on necessary materials online being available). | We have looked into Shoshone as an example of a language that has an online dictionary. Hoopa is another language. | 0.5 🟢 |
KR2 | Adam utilizes his connections and relationships with past interviewees to gain support for this objective | 5 alumni interviews have been conducted, will be scheduling more in coming weeks. Support acquired. Initial thoughts have been incorporated in lexicon idea so far. Adam will make Wiki page for interview results | 0.5 🟢 |
KR3 | The dictionary/lexicon has been developed and is functioning | Need to meet on programming specifics | 0 🔴 |
KR4 | Finally Dante can integrate this model/lexicon to be used to teach the language in the ancient Greek platform interface. | | 0 🔴 |


 2 | Objectives and Key Results (OKRs) | Notes | Score |
--- | --- | --- | --- |
O | **Create interface to interactively teach Ancient Greek with an AI avatar.** | | 0.3 🟡 |
KR1 | Create basic ChatBot to teach concepts with LLMs | Did this in our MVP | 0.5 🟢 |
KR2 | Expand this to a virtual AI avatar tutor who talks to user | Done | 0.3 🟡 |
KR3 | Expand this to a virtual AI avatar teaching lesson-by-lesson | In progress | 0 🔴 |
KR4 | Simulate historical events and dialogues with historical figures in these individual lessons | Not really started yet but hope to complete | 0 🔴 |


## Key Performance Indicators


Key Performance Indicators (KPIs) | Details | Relevant Metrics and Notes | Score |
--- | --- | --- | --- |
Avg session duration | Should be tracked from application launch to 10+ minutes of inactivity, We should subtract the period of time from total time - last action to account for inactivity (we assume the user forgot to exit app).Can also track with number of chats or message exchanges in dialogue with the tutor, since we also have conversation mode (spoken and written). | In our sharing of the MVP with non-Stanford users, most of them just sent one basic message to the chatbot and left. One of my friends had a full conversation. However this was not our full interface, which now includes a virtual avatar, speech, and Greek/English subtitles for the full immersion experience. | 0.7 🟢 |
% of users who return after first use | Can be tracked with Supabase user ID’s. | Has not been done yet because no long term users yet | 0 🔴|
% of users who return after a week of first use | Can be tracked with Supabase user ID’s. | Has not been done yet because no long term users yet | 0 🔴|
number of lessons completed by user (maybe average per session) | I am structuring out the lessons to learn Ancient Greek from scratch, so tracking number of lessons maybe can help us get an idea of how bored or distracted someone gets is on average when using the interface | Have not deployed the lesson-by-lesson version of the app yet. Can likely just track this with the Supabase memory data for each user ID. | 0 🔴|
Duplicate entry rate | Can track the number of duplicate entries through evaluating pairwise Levenshtein distances (Ld) between adjacent lexicon entries to determine if they are in fact the same word, if it meets Ld threshold $T$ $$r = \frac{\text{number of entry pairs with distance} \leq T}{\text{total number of pairs evaluated}}$$ | Not yet implemented | 0 🔴|
% accuracy of lexicon entries to actuals | Randomly sample lexicon entries and check accuracy in English translation and pronunciation | Not yet implemented | 0 🔴|