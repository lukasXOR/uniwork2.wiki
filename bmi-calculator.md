This app will calculate BMI based on a persons height and weight.
# Activity Diagram
![Capture](https://user-images.githubusercontent.com/50531317/220178153-317708a9-c659-4849-9b7e-a2bdc371d7be.PNG)
# Starting menu
## Enter unit
![bmi 1](https://user-images.githubusercontent.com/50531317/220785836-7850fbf3-4c7e-4535-9089-a9b196e736f6.PNG)
## Enter weight
![bmi 2](https://user-images.githubusercontent.com/50531317/220785837-fbb212c3-85a6-4290-81df-76ef59013e61.PNG)
## Enter height
![bmi 3](https://user-images.githubusercontent.com/50531317/220785838-52dbf9b3-996b-405d-884e-93f3d5a62dc4.PNG)
## Output BMI, Weight Class, BMI Value Inaccuracy Warning and the WHO Weight Table
![bmi 4](https://user-images.githubusercontent.com/50531317/220785835-15e4396e-0532-4401-9caa-c5e39779554b.PNG)
## Format error (letters / symbols)
![bmi err 1](https://user-images.githubusercontent.com/50531317/220788268-ee641925-dfd8-4da2-929d-6bf67c61c2ed.PNG)
## Menu option out of range (letters / symbols)
![bmi err 2](https://user-images.githubusercontent.com/50531317/220788270-12693ca5-ba7f-4319-964e-8f096ab32a94.PNG)
# Class Diagram
![BMI class](https://user-images.githubusercontent.com/50531317/220180974-79129a59-e3cc-4ae1-a5c8-3819d23c2bdb.PNG)
# Demo
https://user-images.githubusercontent.com/50531317/222958754-5cc1ab0e-d904-4fdd-a2d6-9958f429d5ae.mp4
# Testing
## Unit Testing (12 Metric)
![apptest2](https://user-images.githubusercontent.com/50531317/220852740-33ed9ce6-d6ef-4229-a02d-caea57ba0b96.PNG)
## Black box Testing (12 Imperial)
| Test | Data | Data | Expected | Actual | Comments
|---|:-:|:-:|:-:|:-:|---|
| Underweight Min | weight 100 | height 5.3 | 18 | 18 | ok |
| Underweight Max | weight 150 | height 6.4 | 18 | 18 | ok |
| Normal Min | weight 100 | height 5 | 19 | 19 | ok |
| Normal Max | weight 200 | height 6.4 | 24 | 24 | ok |
| Overweight Min | weight 130 | height 5 | 25 | 25 | ok |
| Overweight Max | weight 215 | height 6.4 | 26 | 26 | ok |
| ObeseI Min | weight 155 | height 5 | 30 | 30 | ok |
| ObeseI Max | weight 195 | height 5.4 | 33 | 33 | ok |
| ObeseII Min | weight 205 | height 5.3 | 36 | 36 | ok |
| ObeseII Max | weight 215 | height 5.2 | 39 | 39 | ok |
| ObeseIII Min | weight 205 | height 5 | 40 | 40 | ok |
| ObeseIII Max | weight 215 | height 5 | 42 | 42 | ok |
# BMI Chart Used for referencing categories
![BMI_Chart](https://user-images.githubusercontent.com/50531317/220779443-61308671-76ed-4861-9cd4-49372613b372.jpg)
# Web App
## Select App
![web1](https://user-images.githubusercontent.com/50531317/220847559-1fc72955-5f7c-40ea-90b5-79e837b2ee24.PNG)
## Input measurements
![web4](https://user-images.githubusercontent.com/50531317/220847606-eb6f0600-fc6a-4346-a141-6f314285273a.PNG)
## Output BMI and weight class
![web5](https://user-images.githubusercontent.com/50531317/220847628-f97f2e60-eb02-4b90-908c-c8618f48796b.PNG)
### Demo
https://user-images.githubusercontent.com/50531317/221613103-4bfabe24-7c85-49b1-8ed9-df068382f441.mp4
# Evaluation
1. Allow the user to go back to a previous option if they entered a wrong unit instead of having to restart the program. For example, if the user wants to use the imperial format but picks metric and doesn't realise this until they are entering the units, they can have the option to go back and switch.
2. Let the user input what ever unit they want and let the program determine the unit system and calculate it accordingly.
3. Display messages on what the user should do if they have an abnormal category, For example, if they are classed as Obese, then tell them to lose weight by an amount that would class them as Normal.
4. Make adjustments to the calculations to account for BAME groups.
5. Calculate and display recommended calorie intakes for the user.