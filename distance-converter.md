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
https://user-images.githubusercontent.com/50531317/218490698-7e0fd6bd-f700-4013-b1d9-f61346d9198f.mp4
# Testing
## As VS Code doesn't have a testing function like Visual Studio I made a modification to the program
### This will pick 10 random units and a measurement and will output them together.
![11](https://user-images.githubusercontent.com/50531317/218336020-485f3d54-53ff-4773-bacf-bdefa4e7e53d.PNG)
### I referenced it with the conversions given and they were correct
![23432](https://user-images.githubusercontent.com/50531317/218336228-ba2a5894-9016-44f0-8191-631376e83b83.PNG)
# Valid Testing
| Test | Data | Expected | Actual | Comments
|---|:-:|:-:|:-:|---|
| feet to yards | feet 561177 | 187059 | 187059 | ok |
| miles to inches | miles 272028 | 17235694080 | 17235694080 | ok |
| feet to miles | feet 847855 | 160.6 | 160.6 | ok |
# Invalid Testing
| Test | Data | Expected | Actual | Comments
|---|:-:|:-:|:-:|---|
| Unit measurement | 234miles | Error message and retry | Error message and retry| ok |
| Unit choice | 7 | Error message and retry | Error message and retry| ok | 