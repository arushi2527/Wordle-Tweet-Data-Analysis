**Wordle Tweet Analysis 🟩🟨⬛**

--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
📌 Overview

This project analyzes Wordle game results shared by users on Twitter. Wordle players often post their game grids using colored emojis (🟩, 🟨, ⬛), and this project extracts meaningful insights such as:

Guess distribution (how many attempts it took to solve the puzzle)

Correct, misplaced, and incorrect letter counts per guess

Final guess identification

The goal is to clean and parse raw tweet text into structured data for further data analysis & visualization.


----------------------------------------------------------------------------------------------------------------------------------------------------------

⚙️ Features

Preprocessing of raw Wordle tweets

Emoji standardization (⬜ converted to ⬛ for consistency)

Parsing of up to 6 guesses per game

Extraction of per-guess statistics:

✅ Correct letters (🟩)

⚠️ Wrong spot letters (🟨)

❌ Incorrect letters (⬛)

Detection of final guess attempt



-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📌 Dependencies

-Python 3.8+

-pandas

-numpy

-matplotlib

-seaborn




----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📊 Results & Findings

**1. Wordle Tweets by Day**
<img width="848" height="475" alt="image" src="https://github.com/user-attachments/assets/ba20c4e9-c383-45b1-8631-95e8dbf4376f" />

- Tweet volume shows a sharp spike on Jan 27, 2022 (~16k tweets).

- Before the spike: tweets ranged 2k–6k daily.

- Afterward: activity stabilized at a higher baseline (6k–8k daily).

- Indicates Wordle’s viral breakout and sustained popularity.


---------------------------------------------------
**2. Number of Wordle Attempts**

<img width="837" height="475" alt="image" src="https://github.com/user-attachments/assets/9aa341e9-b6cf-47b6-918a-81c50d3b41eb" />

Most players solved Wordle in 4 attempts, followed by 3 and 5 attempts.

Very few solved it in 2 attempts, suggesting luck or strong vocabulary.

A decent number took 6 attempts, showing the game balances challenge and accessibility.

----------------------------------------------------
**3. Wordle Average Result by Guess Number**

<img width="1189" height="495" alt="image" src="https://github.com/user-attachments/assets/6fe6c658-a87b-4224-8c5f-07da135db4c4" />

Correct letters steadily increase with each guess, peaking around guess 5.

Wrong spot letters (yellow) are most common in the early guesses (1–2), then decline — showing players refine placement over time.

Incorrect letters (gray) drop sharply after guess 1, as players eliminate bad options.

------------------------------------------------------
**4. Most Common Correct First Letter Guess**

<img width="818" height="452" alt="image" src="https://github.com/user-attachments/assets/b8e3889a-3b1d-4e64-a3e1-292f8df60e37" />

E, A, R, and T are the most common correct first guesses, making them strong starting choices.

Vowels (E, A, O, I, U) appear frequently, confirming their importance in word coverage.

Less frequent letters (X, B, F, G, M, W, K, D, Y) are poor first guesses.

