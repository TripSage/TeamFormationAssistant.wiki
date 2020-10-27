# Test Plan:
We are pairing up with team #22 to compare with various metrics. <br/>
[Team 22 set up instructions.](https://github.com/AmitMandliya/TeamFormationAssistant/wiki/Setting-Up-Development-Environment) <br/>
[Team 22 repo.](https://github.com/AmitMandliya/TeamFormationAssistant) <br/> <br/>
We understand that different teams will have different preferences for their testing setup so we have a couple different suggestions: <br/>
<br/>
1. Docker<br/>
Use a Dockerized image that will deploy the container in the cloud (AWS, Azure, etc). Each tester (lab rat) will receive a different URL. <br/>

2. Single Deployment<br/>
There will be only one URL used to deploy the code. <br/>

3. Local Machine Set up<br/>
Let the testers follow our documentation to set up the project on their local machine.<br/>
<br/>
### There are two setups possible with any implementation:<br/>
<br/>
1. The testers are divided into 2 groups, one being the member and other part being the manager. The "Member" group is given 5 to 6 scenarios which they use to enter the Sign Up page as members. The "Manager" groups is given 3 to 4 scenarios to enter their project details and requirements. Each group uses mock data to test the algorithm.<br/>
<br/>
2. All the testers will act both as manager and member. Mock data is generated. They are given 2 to 3 scenarios as members and 1 to 2 scenarios as project managers. They will first sign up and then enter the project details. <br/>
<br/>
## What to test for:<br/>
<br/>
1. Installation <br/>
<p>a. Compare time taken to install.</p>
<p>b. How any errors faced while installing?</p>
<p>c. How much prerequisite knowledge do you need to set up?</p>
2. Algorithm <br/>
<p>a. If you are a member, are you assigned a project that requires the same skills?</p>
<p>b. If you are a project manager, does the team that is assigned to you fulfill the requirements specified?</p>
<p>b. If you are a project manager, compare the two algorithms from Team 5 and Team 22, which algorithm outputs the most skilled employees?</p>
<p>b. Which algorithm takes the least time to run?</p>
<br/>
Note: These are suggestions for metrics to use, please add on to these questions for a successful project 3. <br/> <br/> 

## One hour time distribution for a tester (assuming each tester will play both member and project manager):
<br/>
* Time: 0 - 10 mins --> Installation of our project. <br/>
--> Analyzers (2) take note of the issues observed during installation and help the tester with any issues. <br/> <br/>
* Time: 11 - 35 mins --> Test our project. <br/>
--> 5 minutes: tester enters data based on "Member" scenario.<br/>
--> 5 minutes: tester enters data based on "Manager" scenario.<br/>
--> 2 minutes: tester runs algorithm.<br/>
--> 10 minutes: check to see if the member and manager scenarios are fulfilled. <br/>
--> 2 minutes: store the team table. 
--> Analyzers: take note of any issues, measure time taken for each task, help member in case of any issues. <br/> <br/>
* Time 31 - 40 mins --> Installation of Team 22's project. <br/>
--> Analyzers (2) take note of the issues observed during installation and help the tester with any issues. <br/> <br/>
* Time 41 - 55 --> Test Team 22's project. <br/>
--> 10 minutes: tester enters member and manager data. <br/>
--> 2 minutes: tester runs algorithm. <br/>
--> 10 minutes: compare team tables for both projects to check whose algorithm satisfies the scenarios best. <br/> 
--> Analyzers: take note of any issues, measure time taken for each task, help member in case of any issues. <br/> <br/>
* Time 55 - 60 mins --> Feedback Form <br/> <br/> 

## Examples of Scenarios: <br/> 
Member: Your name is Jessica Smith. You are a Front-End Developer who is skilled in Javascript, HTML, and CSS. You have 2 years of experience in that role and want to earn more than your current salary of $30/hour. You want to find a project perfect for your skillset and where you can allot at most 30 hours per week. <br/>  <br/> 
Manager: Your project's name is 'TripSage' and you need to deliver it in a month's time from now. The goal is to create a smart itinerary maker using Django, Javascript, and AJAX. You estimate to need 3 people for the team, two backend developers and one frontend developer. You want to make sure that your front-end developer is highly experienced. Your maximum budget given to you by management is $40,000, but you hope to create a team for less than that amount. 