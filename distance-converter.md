This app will convert from and to 6 different units of measurements.
# Activity Diagram
![Capture](https://user-images.githubusercontent.com/50531317/218334305-0fadf9b1-fd48-4e8c-9368-f2dbe2d0359a.PNG)
# Starting menu
### Option from
![1](https://user-images.githubusercontent.com/50531317/218334879-a31ab61c-3112-4905-901a-ab56b3bc893e.PNG)
### Option to
![2](https://user-images.githubusercontent.com/50531317/218334880-102a994b-0144-4efb-8cf0-3e8717036c29.PNG)
### Option distance
![3](https://user-images.githubusercontent.com/50531317/218334881-0ef8de74-a16b-42b5-a34b-0f3692e62efb.PNG)
### Output conversion
![4](https://user-images.githubusercontent.com/50531317/218334882-6bac1057-5540-4126-b7f7-53640837c963.PNG)
### Format error (letters / symbols)
![5](https://user-images.githubusercontent.com/50531317/218334884-ceb61921-468d-491c-882d-b413b45d8da4.PNG)
### Menu option out of range
![6](https://user-images.githubusercontent.com/50531317/218334885-7744047f-cdae-414c-9548-f1fa14c3c49c.PNG)
### Demo
https://user-images.githubusercontent.com/50531317/222958812-d091c989-8202-4878-bc84-a1f1318cbc97.mp4
# Class Diagram
![distance converter dia](https://user-images.githubusercontent.com/50531317/220180859-2a0ad823-e4ef-4ad9-bd08-77782bcc2434.PNG)
# Testing
## There are 36 tests including from and to conversions of all the units.
![apptest1](https://user-images.githubusercontent.com/50531317/220852794-05a47b63-7e07-4a8d-80bd-3dc6fe49c4cf.PNG)
# Valid Testing
| Test | Data | Expected | Actual | Comments
|---|:-:|:-:|:-:|---|
| feet to yards | feet 561177 | 187059 | 187059 | ok |
| miles to inches | miles 272028 | 17235694080 | 17235694080 | ok |
| feet to miles | feet 847855 | 160.6 | 160.6 | ok |
| centimetres to inches | centimetres 432905 | 170435.039 | 170435.039 | ok |
| yards to miles | yards 934578 | 531 | 531 | ok |
| metres to feet | metres 3452| 11326 | 11326  | ok |
# Invalid Testing
| Test | Data | Expected | Actual | Comments
|---|:-:|:-:|:-:|---|
| Unit measurement | 234miles | Format Error message and retry | Format Error message and retry | ok |
| Unit choice | 7 | Out of range Error message and retry | Out of range Error message and retry| ok | 
| Unit choice | aaa | Format Error message and retry |Format Error message and retry | ok | 
# Web App
![web1](https://user-images.githubusercontent.com/50531317/220848423-c3ecb79d-a39c-4dc8-9da3-a6e2a9e698be.PNG)
## Input units and from conversion
![web2](https://user-images.githubusercontent.com/50531317/220848585-9e308781-f642-423c-88b0-299eb122dc61.PNG)
## Output conversion
![web3](https://user-images.githubusercontent.com/50531317/220848696-80c2aada-26fc-40a1-8708-0d3631e5bb11.PNG)
### Demo
https://user-images.githubusercontent.com/50531317/222959026-7931504f-c443-4dd1-941f-673f08950eae.mp4
# Evaluation
1. For large conversions the program would output exponents eg. 1.555555E+21. Instead of this I could output something like (1.555555^21)
2. Output the formula that was used to make the calculation
3. Allow the user to change terminal text/background colour if it makes them see the screen easier
4. Add a menu option to exit the program instead of the user manually closing the terminal
5. Instead of outputting a conversion by getting multiple inputs separately from the user. List the units that are available to use and let the user enter in the full prompt for example, the user could say "50 miles to metres" and the program could finish the line with "50 miles to metres is 80467". This would save time for the user.