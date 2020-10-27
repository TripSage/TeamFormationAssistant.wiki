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
> <p>a. Compare time taken to install.</p>
> <p>b. How any errors faced while installing?</p>
> <p>c. How much prerequisite knowledge do you need to set up?</p>
2. Algorithm <br/>
> <p>a. If you are a member, are you assigned a project that requires the same skills?</p>
> <p>b. If you are a project manager, does the team that is assigned to you fulfill the requirements specified?</p>
> <p>b. If you are a project manager, compare the two algorithms from Team 5 and Team 22, which algorithm outputs the most skilled employees?</p>
> <p>b. Which algorithm takes the least time to run?</p>
<br/>
Note: These are suggestions for metrics to use, please add on to these questions for a successful project 3. <br/>

## One hour time distribution for a tester (assuming each tester will play both member and project manager):
<br/>
* Time: 0 - 10 mins --> Installation of our project. 
> --> Analyzers take note of the issues observed during installation and help the tester with any issues.
* Time: 11 - 35 mins --> Test our project.
> --> 