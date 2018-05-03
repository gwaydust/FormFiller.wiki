Welcome to the FormFiller wiki!
Environment: UATc 

System Date: 3rd April, 2018 

Calendar Date: 3rd April, 2018 

Test Case ID: TS.WIN.b4.0130.2.1.38 

Description of the Test scenario: 
Edit Player associated with Event Template 

Description of the Defect: 
Even with Effective Update date already input, could not edit player associated with Event Template 

Steps to Reproduce: 
1. Under Data Management > Name Profile > Player 
2. Select a Player, e.g. Gareth Bale, from team Real Madrid, which is associated with an Event Template 
3. Edit any player information 
4. Enter any future Effective Update Date 
5. Click "Update" to edit 

Actual Result: 
Display warning message “is associated with an Event Template”, could not edit the profile unless by removing the Team association with Real Madrid. 

Expected Result: 
If user had entered “Effective Update Date”, the edit should be permitted and submitted for further approval (Ref: FR_1108) 