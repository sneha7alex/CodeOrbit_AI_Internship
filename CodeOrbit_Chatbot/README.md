# Rule-Based Chatbot
**CodeOrbit Tech · AI Internship · Task 1**

## Aim
Build a simple chatbot that answers user messages using predefined rules and keywords, with a fallback reply for unknown input.

## How it works
1. A list of `(pattern, reply)` rules is stored in the code (greetings, name, internship, Python, thanks, bye).
2. The user's message is converted to lower case.
3. The rules are checked from top to bottom using Python's `re` module (pattern matching).
4. The reply of the first matching rule is returned.
5. If no rule matches, a fallback message is returned.
6. The chat ends when the user types "bye".

## Dataset
No dataset is needed. The rules are written in the code.

## Tools
Python, `re` (regular expressions), Google Colab

## How to run
Open `CodeOrbit_Chatbot.ipynb` in Google Colab and click **Runtime → Run all**.

## Output
![output](chatbot output.png)

## Learnings
Learned how rule-based logic and pattern matching can drive a simple conversation, and why a fallback reply is needed.
