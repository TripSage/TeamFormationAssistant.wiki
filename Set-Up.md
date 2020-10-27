## General set up: <br/>
`git clone https://github.com/TripSage/TeamFormationAssistant.git` <br/>
`cd TeamFormationAssistant` <br/>
`python3 -m venv venv` <br/>
`source venv/bin/activate` <br/>
`pip install -r src/requirements.txt` <br/>
<br/>
## To generate mock data: <br/>
`npm i faker` <br/>
`npm i --save lodash.samplesize` <br/>
`cd mock_data` <br/>
`node mock_data.js <number of members> <number of projects>` <br/>
<br/>
The file will generate random data to fill the Member, Project, and Requirement tables. This can be used to test the algorithm. <br/>
A few notes on the implementation: <br/>
<br/>
The mock data that is created is deployed directly to the database. <br/>
Use with caution. The script automatically drops and recreates all related tables to guarantee a fresh set of data. <br/>
It does this by using a stored procedure in the database called reset(). <br/>
<br/>
## Running Front End (React): <br/>
`cd FrontEnd` <br/>
`npm start`<br/>
<br/>
If facing any errors, try removing node-modues and run: <br/>
`npm install` <br/>
<br/>
## Running Back End (Flask): <br/>
`cd BackEnd` <br/>
`flask run` <br/>
<br/>
## Running Algorithm: <br/>
`cd BackEnd` <br/>
`python TeamAssigner.py` <br/>
<br/>
The algorithm uses the data from Member, Project, and Requirements to match the skills of the member to the requirements of the project and fills up the Team table.
