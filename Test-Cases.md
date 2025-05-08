## Definition
This page defines the E2E test cases that are required to be covered within the application and possibly within the presentation.

The following icons will represent one actor:
- 🚚 The truck driver
- 🔊 The driver-sided system
- 🧔‍♂️ The dispatcher
- 🖥️ The dispatcher-sided system

### Case 1 - Working Example
🚚 Does not feel well -> "Hey I am driver "D05" and I am not feeling well. I can't take my shift" <br/>
🔊 "I'm sorry to hear that. Thank you for the information. I noted that driver "D05" will not take his next shift."<br/>
-- <br/>
🖥️ New changes have been reported. Do you want to refresh?<br/>
🧔‍♂️ \<Click refresh\><br/>
🖥️ Examples of the changed routes visualized within Open street map.<br/>
[END]<br/>

### Case 2 - Invalid Example
🚚 Does not feel well -> "Hey I am driver "P456" and I am not feeling well. I can't take my shift" <br/> (D has been miss-classified ad P)<br/>
🔊 "I'm sorry to hear that. Thank you for the information. Unluckily the id "P456" is not mapped to any driver. Can you provide your correct id please? / Please try again" [Depends on Mathias]<br/>
--<br/>
[END]<br/>

### Case 3 - Missing Details Example
🚚 Does not feel well -> "Hey, I dont feel well" / "Hey, I am Jens Müller. I am not feeling good."<br/>
🔊 "Hey, I am sorry to hear that. I need further details to handle your request. Could you provide your id? / Please try again?" [Depends on Mathias]<br/>
--<br/>
[END]<br/>

## Trucks and Trailers
The same test cases could be defined for trucks and trailers. Whether we implement them depends on the remaining time.
Reasons why these parts might fail are because of technical failures etc.


Requirement for Open Street Map / ...:
Show n routes
Show n stops per route n <= 2
Coloring (n colors)?