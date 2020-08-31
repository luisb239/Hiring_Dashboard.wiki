# Index
* [Meeting 31/08/2020](#meeting-31082020)
* [Meeting 21/08/2020](#meeting-21082020)
* [Meeting 14/08/2020](#meeting-14082020)
* [Meeting 07/08/2020](#meeting-07082020)
* [2nd Meeting 31/07/2020](#2nd-meeting-31072020)
* [1st Meeting 31/07/2020](#1st-meeting-31072020)
* [Meeting 30/07/2020](#meeting-30072020)
* [Meeting 27/07/2020](#meeting-27072020)
* [Meeting 17/07/2020](#meeting-17072020)
* [Meeting 10/07/2020](#meeting-10072020)
* [Meeting 26/06/2020](#meeting-26062020)
* [Beta Demonstration 24/06/2020](#beta-demonstration-24062020)
* [Meeting 19/06/2020](#meeting-19062020)
* [Meeting 12/06/2020](#meeting-12062020)
* [Meeting 05/06/2020](#meeting-05062020)
* [Meeting 03/06/2020](#meeting-03062020)
* [Meeting 22/05/2020](#meeting-22052020)
* [Meeting 15/05/2020](#meeting-15052020)
* [Meeting 12/05/2020](#meeting-12052020)
* [Meeting 08/05/2020](#meeting-08052020)
* [In-Team Meeting (2/2) 24/04/2020](#in-team-meeting-22-24042020)
* [Integration Meeting 24/04/2020](#integration-meeting-24042020)
* [In-Team Meeting (1/2) 24/04/2020](#in-team-meeting-12-24042020)
* [Meeting 20/04/2020](#meeting-20042020)
* [Meeting 17/04/2020](#meeting-17042020)
* [Meeting 09/04/2020](#meeting-09042020)
* [Meeting 03/04/2020](#meeting-03042020)
* [Meeting 02/04/2020](#meeting-02042020)
* [Meeting 19/03/2020](#meeting-19032020)
* [Meeting 18/03/2020](#meeting-18032020)
* [Meeting 16/03/2020](#meeting-16032020)
* [Meeting 05/03/2020](#meeting-05032020)
* [Meeting 04/03/2020](#meeting-04032020)
---
# Meeting 04/03/2020
* Date: 04/03/2020 17:00
* Location: Gfi
* People: Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

## **Introduction**

## **Discussion about possible technologies**

- React was accepted as a possible alternative to Angular. Cautioned due to low support in-company. Suggested since it's going to be lectured in DAW.
- TypeScript also accepted as a possible alternative to vanilla JavaScript (JS). Although it limits JS's capabilities, its the preferred language of Angular and it provides more support for code structure.
- Postgresql agreed on

## **Client and its current solution**

- Our clients are the recruitment and manager teams of the company
- The current solution is an excel file divided into 3 files: Requests, Candidates and an overall view of it all
  - Problems:
    - Low Readability
    - No access protocol

## **Our solution**

### Minimum Requirements

- The new solution would be a mobile-first web application with possible deployment in the cloud.
- Restricted access based on the user's role
- An SSL connection with certificates
- Email notifications for stakeholders

### Optional Requirements

- Candidate read-only access
- OAuth with LinkedIn
---
# Meeting 05/03/2020
* Date: 05/03/2020 16:00-16:30
* Location: ISEL
* People: Filipe Freitas, Gonçalo Pestana, Luís Barros, Pedro Tereso

- Established contacts between advisors
- Discussed possible extension of the project by including a mobile app
---
# Meeting 16/03/2020
* Date: 16/03/2020 15:00-15:40
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

- CV is not necessarily a file in a database
- Office 365 Identity Provider
- Possible integration of another project for user authentication
- For now, a simple Passport authentication module
- The process is kept open while the candidate hasn't started working for such a position
- Hardware Architecture
- Alter to optional functionalities
- Refinement or improvements
- Add to assumptions the association of tasks with tests
---
# Meeting 18/03/2020
* Date: 18/03/2020 14:30-15:00
* Location: Video Call
* People: Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

- Presented initial prototype
- Presented EA model. Agreed

- Interview details, score, candidate seniority(optional), Starting Date
  - [x] Several attributes with different data types(facilitates queries, how to implement?), or a single text attribute which englobes all the attributes(not queryable, easy to implement).

- Job opportunities owners and recruiters permissions
  - [x] Can job owners affect the process phase of candidates(Withdrawn, Rejected Client,..), as recruiters do?

- [x] Excel - "Data de envio da descrição do perfil", "Estado CSL" ?? → Centro de Serviços, configurável
- [x] Requerimentos para a apresentação - PowerPoint??

## DB

- Candidate's Profile Info stored as text attribute, single column.
- Other Candidates attributes:
  - available (if a candidate is available for other opportunities),
  - unavailability_reason (only useful when available = false, NULL otherwise),
  - opportunities_profile (opportunities the candidate might be interested in the future).
- Candidate attribute Started?

## Assumptions

- Job opportunity owner creates a job request and assigns a recruitment team.
- Recruitment team identifies candidates for the position filling their CV(attribute in DB).
- After the candidate has been assigned to a job request, he is required to undertake several steps to be accepted for the job.
- Those steps require, among others, technical/organizational interviews, on which the recruitment team will evaluate the candidate and update the candidate profile(Profile Info).
- Each step will have its notes: Technical Interview(interview details, score,...), Job Offer(Relevant remarks), Offer Accepted(Starting Date).
- If the candidate wasn't able to follow all the required steps of a former opportunity (unavailability_reason) he might be available for other opportunities (available, opportunities_profile).
- The entire process of recruitment is only completed once the candidate starts his duties.
---
# Meeting 19/03/2020
* Date: 19/03/2020 16:00-16:30
* Location: Video Call
* People: Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

- Q&A
- Presenting the first draft for company presentation
- Suggestions and Establishing Points
  - Seniority → Qualitative
  - Service Center has its qualitative measurements
  - Explain the diagrams better. 
  - The profile creation date is a timestamp that remotes to the creation of the candidate's profile
  - Add a time range for skills for more specific querying
  - Create a backlog for recruitment
  - **Add support for *swim lanes*** → Horizontal grouping of opportunities
  - Expose Functionalities on the homepage to reduce clicks per page
---
# Meeting 02/04/2020

* Date: 02/04/2020 16:00-17:00
* Location: Video Call
* People: Gonçalo Pestana, João Pereira, Luís Barros, Mafalda Nuneva, Paulo Monteiro, Pedro Tereso, Vera Conceição

- Greetings

- Approach

- Potential Workflow

- Prototype

- Q&A

  - Question: Who will associate a recruitment team to a request?
    - Answer: The recruitment team leader at the moment
  - Question: Is there any criteria for the candidates' evaluation score and seniority?
    - Answer: The score is evaluated in a rank of 0 to 100 in percentages. The score is only specific to a couple of types of requests since some job offers don't have technical interviews.
  - Question: Can the number of phases and attributes vary between requests?
    - Yes, 2 requests can have a different number of phases.
    - Attributes can also vary depending on the ongoing request.

- Advice

  - Add another phase → Process Finished.
  - When assigning a candidate to a request, if the candidate has already had a first interview not long ago, on another request, the recruiter might choose to skip the first interview on the new request or copy the old interview information on to the new one.
  - Typified attributes(Skill, State, State_CSL,..) → already in use.
  - History of unavailability reasons (Process).
    - The recruitment team has a leader. The leader has access to all requests created, he also assigns a recruitment team to a request. The leader can also assign one or more recruiters his position.
  - Requests Profiles sent, this should predefine the workflows.
---
# Meeting 03/04/2020

* Date: 03/04/2020 16:00-16:30
* Location: Video Call
* People: Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

Question: Endpoints → Query Strings or Path?

- pull query logic to the server's side
- more endpoints = more work to be done on the server's side
- more query strings = more work to be done on the client's side

Question: Export data functionality

- How hard would it be?
  - The functionality wouldn't be too hard to implement with the help of some libraries for Angular or Node.js
- How necessary is it?
  - Very interesting functionality, although we can assume it's mostly Optional
- Predefined phases for fixed requested profiles
  - When creating a request the job owner will choose a predefined template. This template contains a series of other predefined phases which will establish the template workflow.
---
# Meeting 09/04/2020

* Date: 09/04/2020 17:00-17:30
* Location: Video Call
* People: Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

- Do a challenge of the model by using the report
- Salary trend attribute present in the last phase (Company's proposal)
- Reduce the number of attributes by making some of them primaries
- Possibility of integrating another project (User validation and authentication)
---
# Meeting 17/04/2020

* Date: 17/04/2020 16:00-16:30
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

- [x] Where to figure out the status code to the response (API or Service)

  - API should apply the status code

- [x] Convert query string into a database query
  - Code example provided by João Pereira
```javascript
  'use strict'
  const debug = require('debug')('allocations-dal-postgres')

  class AllocationsDAO {
      static init(database) {
          return new AllocationsDAO(database)
      }

      constructor(database) {
          this.database = database
      }

      async getAllocation(activityId, personId, start, end) { 
          const query = {
              name: 'GetAllocation',
              text: 
                  'SELECT * ' + 
                  'FROM v_allocated ' + 
                  'WHERE (activity_id = $1 OR $1 is null) AND (person_id = $2 OR $2 is null) ' + 
                  'AND ("until" > $3 OR $3 is null) AND ("from" < $4 OR $4 is null)',
              values: [activityId, personId, start, end]
          }

          debug(`:: query ${JSON.stringify(query)}`)

          const result = await this.database.query(query) 

          if(result.rowCount){
              return result.rows.map(entry => extract(entry))
          }
          return null
      }
  }

  function extract(result) {
      return {
          person: result.person,
          activity: result.activity,
          profile: result.profile,
          seniority: result.seniority,
          description: result.description,
          personId: result.person_id,
          activityId: result.activity_id,
          profileId: result.profile_id,
          from: result.from,
          until: result.until
      }
  }
  module.exports = { AllocationsDAO }
```

- [x] Map database tables and attributes in a separate module in the server

  - Separate into smaller modules

- [x] Swagger trial terminated

  - Try Postman

- [x] Webpack?

  - [Not necessary, Angular already delivers a built-in alternative](https://angular.io/cli/build)
---
# Meeting 20/04/2020

* Date: 20/04/2020 16:00-16:30
* Location: Video Call
* People: Diogo Botelho, Filipe Freitas, Gonçalo Pestana, José Simão, João Barata, João Pereira, Luís Barros, Pedro Tereso, Tiago Matias

- First meeting regarding the integration of the Authentication and Authorization project
- Presented project needs
- Addressed the possibility of Office 365 being added to the other team's project
- Established meetings for better integration and workflow between projects
---
# In-Team Meeting (1/2) 24/04/2020

* Date: 24/04/2020 16:00-16:30
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

## Why are we using the module node-postgres instead of an ORM?
  - We already have implemented several data access modules using the library, and there would be no great advantages justifying the implementation of the ORM
  - node-postgres advantages
    - Parameterized Query → Prevents SQL Injection
    - Named Prepared Statement
      - Allows the query execution plan to be cached on the PostgreSQL server on a per-connection basis.

## Suggestions
- Choose a style and use it in the project (semicolon, camelCase)
  - Possible integration of a *checkstyle* mechanism to enforce it
- Circular dependency between modules its not desirable
  - Solution → Convert dependencies relations into a tree
  - Assign a DAO (Data Access Object) for each current mapping, ORM style
- Typify errors in service module → Allows the routes modules to build the response according to the error received.

- Suggested the review of the code through the creation of a new git branch (Review)
- Presented the first steps made towards the client app (Angular)
  - The first problem encountered is the implementation of the swim lanes
---
# Integration Meeting 24/04/2020

* Date: 24/04/2020 16:30-17:00
* Location: Video Call
* People: Diogo Botelho, Filipe Freitas, Gonçalo Pestana, José Simão, João Barata, João Pereira, Luís Barros, Pedro Tereso, Tiago Matias

## How shall the project integration be done?
  - In case Heroku is chosen for the Web API's deployment
    - A private key should be given to the client app to authorize and protect the usage of the API

- For now, the integration will be made locally
- Our colleagues will supply their code and documentation needed to run their project
  - This will be done using a private Github repository between all members of both groups
  - This repository will contain the latest version of their code
  - Any issues/questions that may arrive should be addressed with the other group
---
# In-Team Meeting (2/2) 24/04/2020

* Date: 24/04/2020 17:00-17:10
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, Luís Barros, Pedro Tereso

## Progress Report

- Define the problem being solved in a more in-depth way
- Present a clear solution for it
- Establish how close the project is to the initial plan presented in the project proposal
---
# Meeting 08/05/2020

* Date: 08/05/2020 16:00-16:30
* Location: Video Call
* People: Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

## Functionalities / Views

- Focus on the essentials, postpone the optional functionalities/improvements for later stages(after Beta Version). For example:
  - Admin functionalities (Creation of Workflows, Phases, ...)

## Database

- Referenced tables, characterized with a single key column, were idealized to be simple and afterwards, in a more developed staged of the project, they can be improved, for example in the development of a Back-Office
- Implement business logic in the server's business layer(application), not in the database(triggers/procedures).
  - Consistent Node application
  - Simpler database implementation

## Project Integration

- The best solution for the integration is the module, not the API because:
  - It can maintain the same session
  - Using a remote web application to ensure our app's clients authentication isn't the most secure since we have no guarantees to how our clients' information is being stored and secured
- The other project will adapt their scripts so it doesn't use MariaDB specific syntax and that their clients have no issues using the module with other Database Managers
---
# Meeting 12/05/2020

* Date: 12/05/2020 16:00-16:30
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, Luís Barros, Pedro Tereso

## Views Presentation

- Presented the updated board view, which is already connected to the server

## Beta Report

- Should be more detailed than the last report
- Should present a structure identical to the Project and Seminar documents
  - Divide into several sections
    - Each will have a chapter pointing out the topics that will be discussed within the section
  - Suggested chapters :
    - Workflow
    - Architecture
    - Implementation (previously part of the architecture chapter)
      - Explains every module in more detail
    - Data Model
      - Explains every entity and important relations

## Project Structure

- Rename the controller layer to the interface layer
- Entities should be grouped into more generic modules (in the service layer) to facilitate readability
- Database errors should be handled by the Dal and mapped into service known messages
    - This is useful, for example, when the database used in the application changes
- Parameter validation such as validation of their existence, their obligatoriness or their format should be done in the service layer
---
# Meeting 15/05/2020

* Date: 15/05/2020 16:00-16:15
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

Presented this week's progress:
- Views
  - All Requests
  - Starting to prepare post requests → reading user input
- Server
  - Database implementation updated
  - More info per endpoint → Fewer endpoints

Notes:
- By next week, a date should be defined to present a first draft of the final report;
- It's important to start the integration of the authentication project, to discuss possible features and give feedback
---
# Meeting 22/05/2020

* Date: 22/05/2020 16:00-16:30
* Location: Video Call
* People: Filipe Freitas, João Pereira, Luís Barros, Pedro Tereso

## Weekly Updates

- Create Requests finished

- Candidate Card presents phase attributes

- Server Libraries

- Optimistic approach

  - Catch errors and map them into a "service-readable" error and print it to the console

    - [Joyent Errors](https://www.joyent.com/node-js/production/design/errors)

  - The server should never lose track of the database original error

## Questions

- How to design Statistics View?

  - Search Expandable/Pivot table

    - [Getting started with Angular Pivot Grid using jQWidgets](https://medium.com/front-end-weekly/getting-started-with-angular-pivot-grid-using-jqwidgets-c721f512b9ed)

    - [pivottable](https://www.npmjs.com/package/pivottable)

- Present request details?

  - Yes. Would also be useful to allow updates to the request

## Suggestions

- Focus on the report for now → (Beta Report Version → June 15th)
  - Leave the code on hold → (Beta Demo → June 22nd - 27th)
  - June 1st - Present the first report's draft → structure defined
---
# Meeting 03/06/2020

* Date: 03/06/2020 16:15-16:35
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, Luís Barros, Pedro Tereso

- Skip the Appreciation Notes section
- Merge introduction sections into bigger ones, i.e: Introduction and Report's Organization
- Problem Formulation:
  - The section title should be adapted to fit in the project's context, i.e: Hiring Problem
  - Terminology isn't necessarily an independent section, it could be introduced along with the problem formulation, in a small text describing the problem and its terminology
  - We could close the Problem Formulation with the Workflow explanation currently present on the Functionalities section
- Introduce functionalities with a small text and then explain them in greater detail
- The Architecture section should be less generic and contain more context. The text must explain how the project makes use of the architecture.
---
# Meeting 05/06/2020

* Date: 05/06/2020 16:00-16:30
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

# Key points

- Beta Report Progress
- Authentication endpoints in progress + project integration (Server-Side)
- Card movements are now saved in the database
- Pop up now shows phase attributes values and their type

# Beta Report comments

- Problem Formulation
  - Split into key sections and then detail each section as much as we can
  - Try to answer these questions:
    - Why was the project proposed?
    - What's the necessity/motivation behind it?
    - What does the solution provide?
    - Who's it for?
    - In which context can the solution be applied?

# Deployment

Interesting platforms and tools for deployment:

- Heroku: [https://www.heroku.com](https://www.heroku.com/)
- Google Cloud: [https://cloud.google.com](https://cloud.google.com/)
- Amazon AWS: [https://aws.amazon.com/pt](https://aws.amazon.com/pt/)
- Azure: [https://azure.microsoft.com/pt-pt](https://azure.microsoft.com/pt-pt/)
- Free SSL Certificates: [https://certbot.eff.org](https://certbot.eff.org/)
- Free Domains: [http://www.dot.tk/pt/index.html](http://www.dot.tk/pt/index.html)
---
# Meeting 12/06/2020

* Date: 12/06/2020 12:45-13:15
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, Luís Barros, Pedro Tereso

# General Suggestions

- Always refer to each figure used.
  - "In figure X.X ...", "As shown in figure X.X ...", ...
- Add an appendix section containing the application's web API documentation
- When showing code, explain in detail what it does

# Abstract/Structure

- Blank pages shouldn't be numbered
- Neither Abstract nor References should be chapters

# Introduction

- Explain what Gfi is
- Insert small introductions to Kanban related terms

## Report's Organization

- Detail what will be presented in each chapter and with more detail
- Present with more detail and refer chapter

# Problem Formulation

- Explain what a Kanban Board as well as swim lanes

- Insert images about kanban boards and swim lanes for reference

- Replace "Problem Formulation" for a more contextualized title i.e.:

  "Recruitment Process / Issues"

# Functionalities

- Further detail each functionality
- Specify which users does the app support (Job Owners, Recruiters)
  - Which functionalities are available for each user
- Explain further what is available in each view i.e.:
  - What statistics are we going to let the user obtain
- Add the functionality:
  - Ability to manage the process through drag and drop of the candidate's cards in the kanban board

# Architecture

## Software Architecture

- Don't overuse bullet points, use bolds on the top layer instead
  - This also grants more space for text

# Implementation

## Server

### Interface/Web API
  - Introduce with a small text what express is, its imposed structure(Router,...), how it's being used, how the routes are handled and where are handled
    - Add some screenshots of the router and implemented routes
  - Explain what is a middleware and how it's used for user authentication
  - Explain the several layers in the interface. How the arguments are passed to the corresponding controller, what each controller does...
  - Try to give an example of an endpoint, how it interacts with the server, and refer to the appendix(API documentation)
### Business/Service & DAL
  - Clarify further each implemented module and their responsibility
  - Describe the process of an endpoint execution i.e.:
    - What does the function receive as parameters what does it map into and what is its returned value
  - Create a subsection to reference the error mapping done in each module

## Client

- Give a small text on angular architecture/concepts
  - Describe enough for the reader to know the basics of components
---
# Meeting 19/06/2020

* Date: 19/06/2020 16:00-16:30
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

Date for dry run of the upcoming presentation ⇒ **Monday, June 22nd**

## Suggestions

- Discuss better solutions to suit the project's RBAC needs
- Improve the general aesthetics of the application
- Discuss final version delivery date
---
# Beta Demonstration 24/06/2020

* Date: 24/06/2020 11:00-11:20
* Location: Video Call
* People: Fernando Sousa, Filipe Freitas, Gonçalo Pestana, José Simão, João Pereira, Luís Barros, Pedro Tereso

Presented the beta version of the project.

# Critics/Suggestions

- Substitute code images for text;
- Add more figures and schemas to represent subjects instead of code;
- Change hardware architecture's chapter name. The architecture doesn't represent the hardware in its integrity;
- Refer to the difficulties encountered along with the project;
- Give more emphasis to request's workflow in the presentation;
- Show how the integration is being done (code-wise and image-wise)
---
# Meeting 26/06/2020

* Date: 26/06/2020 16:00-16:30
* Location: Video Call
* People: Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

# New Functionalities

Presented 3 new functionalities that are being implemented:

- Statistics
- Homepage
- Create a Candidate with CV
  - Store CV name and mimetype in database
  - Suggested new endpoint solely responsible for sending the CV to the client
    - Use express ```sendFile()``` method

## Email Notifications

Discussed how to approach the notification system, to be implemented in the application

- Nodemailer: the tool likely to be used

### Suggestions

- Configure test email
- Save the configuration transporter fields in a "Config" table in the database
---
# Meeting 10/07/2020

* Date: 10/07/2020 16:00-16:30
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

## New Functionalities

- Create Candidates implemented
- Candidate's CV can now be downloaded from the candidate detail view
- Statistics
  - Data is now being read from the database
  - Suggested that the table should reduce font and icon size when presented in smaller devices
  - Functionalities to implement
    - Save and import JSON file from local storage
    - Save multiple filter configs to the database using different names
- Nodemailer
  - Avoid spam emails
    - Try with a Gmail account (instead of Sendinblue) or use Sendgrid ([https://sendgrid.com](https://sendgrid.com))
- Server Configurations file
- Pagination on All Requests View to be implemented in the future

## Suggestions and Notes

- **Update meeting with the Gfi members ⇒ End of July (27th onwards)**
- Ensure that all pages can be viewed in any device and orientation
  - Add "breakpoints" in CSS to limit the font size according to the screen dimensions
  - Alter and/or limit component's display for different screen setups
- When possible, deploy the application in Heroku
- Add SonarQube or SonarCloud to the build pipeline
  - SonarQube: [https://www.sonarqube.org](https://www.sonarqube.org)
  - SonarCloud: [https://sonarcloud.io](https://sonarcloud.io)
---
# Meeting 17/07/2020

* Date: 17/07/2020 16:00-16:15
* Location: Video Call
* People: Filipe Freitas, João Pereira, Luís Barros, Pedro Tereso

## This week's progress

- Statistics
  - Save and load functionalities implemented
    - The user can save/load the statistics configurations in a JSON file.
  - Save and load statistics configurations
    - The user can save, and load, the configurations(fields, formats, options), given a name to the configurations profile.
- Responsive Views (except for all requests and candidate details)
  - **All Requests:** For small displays on portrait mode, move the filter tab above the table and only present few columns such as Description, Project and Profile.

## Notes

- Missing minor fix to the statistics save functionality. Instead of immediately downloading a file, it should give the user the chance to save the file in his device.
---
# Meeting 27/07/2020

* Date: 27/07/2020 14:00-14:30
* Location: Video Call
* People: Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

Dry run of the upcoming Thursday presentation.

## Progress

- All views are now responsive
- New Alerts
- Status is now displayed on the cards

## Suggestions/Notes

- Present a list with all missing features (ordered by priority)
- Present richer examples
- Be more explicit on some components
- Emphasise the board columns connection to the candidates

## User management

- Can be done using the Authization Web Application ⇒ Back Office
- Test the need for another server dedicated to this application
---
# Meeting 30/07/2020

* Date: 30/07/2020 15:30-16:15
* Location: Video Call
* People: Gonçalo Pestana, João Pereira, Luís Barros, Paulo Monteiro, Pedro Tereso

Application Presentation to company stakeholder:

- Current functionalities presented;
- Also talked about features to be implemented next.

Suggested another presentation to be scheduled for second stakeholder who could not be present.

---
# 1st Meeting 31/07/2020

* Date: 31/07/2020 16:00-16:40
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

Alphabetically sort the candidates cards;

Define strategies for concurrency situations:

- Smash old updates or preserve first arrival and warn second comers?
  - Most interesting strategy would be the latter however it's more complex
  - Timestamps should be implemented
- Explain the situation and it's resolution on the report with bibliography

# To-do

- Filter requests on board
- Pagination on All requests
- Create more "real-life" like email to test if the email can arrive to the user's inbox

---
# 2nd Meeting 31/07/2020

* Date: 31/07/2020 17:00-17:30
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, Luís Barros, Pedro Tereso

# Delivery Calendar

August 15th ⇒ End of Application Development

September 1st ⇒ Conclusion of the report

Until September 12th ⇒ Retouch report

[What's Left](https://github.com/luisb239/Hiring_Dashboard/wiki/What's-Left%3F)

---
# Meeting 07/08/2020

* Date: 07/08/2020 16:00-16:50
* Location: Video Call
* People: Gonçalo Pestana, João Pereira, Luís Barros, Pedro Tereso

## This week's progress

Presented new funtionalities:

- Update Candidate
- Update Request
- Notifications
    - Seperate text template from logic
- All Requests Pagination
    - Implementation should rely on db pagination
    - Code example

    ```sql
    postgres: LIMIT $${++this.parameterCount} OFFSET $${++this.parameterCount}
    ```

    ```jsx
    this.text.push({
    	name:'.pag.',
    	text:` LIMIT $${++this.parameterCount} OFFSET $${++this.parameterCount}`,
    	isPaginate: true })

    this.values.push(+pageSize)
    this.values.push(pageNumber * pageSize)
    ```

- Board Filters
    - Should be a text search bar (autocomplete) instead of a dropdown menu

- Concurrency (Not implemented)
    - Application should generate timestamps for each database access and send them to the client
    - Update can only be successfull if timestamp is greater (latest) than the one in the database

## Suggestions

- Delete Request (not really deleting the request, but transition it to the "Archived State". Or delete it but register the request in the table history, ex: HistoryRequest)
- Admin/Recruitment Leader Kanban Board
    - Both admin and Recruitment Team Leader should have access to all requests in the Kanban Board View
        - Update the postgres query to make this possible
- Role: Recruiter, Role Type: Team Leader
    - Drop role type concept and introduce sub role.
        - The authization module already suports role hierarchy

[What's Left](https://github.com/luisb239/Hiring_Dashboard/wiki/What's-Left%3F)

---

# Meeting 14/08/2020

* Date: 14/08/2020 16:00-16:30
* Location: Video Call
* People: João Pereira, Luís Barros, Pedro Tereso

## Weekly updates

[What's Left](https://github.com/luisb239/Hiring_Dashboard/wiki/What's-Left%3F)

- Pagination implemented (client side + server side)

- Board filter with search bar
    - User can search for requests given their description or workflow
    - The search bar works with autocomplete

- Server now handles transactions for write operations;

- Server Concurrency Strategy Implemented
    - Client view timestamp (of the time the data was seen)
    - Timestamp sent in the request body due to the lack of granularity in the header If-Unmodified-Since (milliseconds vs seconds)
    - Timestamp only applied to "root" tables i.e. : Process, Request and Candidate

- Client side fully implemented with route guards 
    - Admins can access all pages with no restrictions
    - Recruiter Team Leaders can do everything except creating requests
    - Job Owners can do everything except adding candidates to the system

- Client Side Error Control
    - Currently typifying the error and applying specific messages according to the situations
    - 404's and 400's status codes are being mitigated by the client-side

- Change the error status 412 (Precondition Failed) occurrences to the status 409 (Conflict)

## Don't forget to mention in the report

- How the concurrency strategy was implemented (advantages/disadvantages)
    - Process, Request and Candidate tables in database now have a timestamp column of the time of their creation or last update
    - If the client wants to update a resource, he must send a timestamp reguarding the timestamp in which he initially saw the resource
    - The server retrieves that timestamp and checks if that timestamp is greater than the timestamp of the resource in the database
    - If the timestamp sent by the client is greater then the resource hasnt been modified since the client last saw it → safe to update resource
    - Otherwise the resource has already been modified, so the server must alert the client that the operation could not be performed (with a 409 status response), and the client must alert the user and refresh the resource.
    - Disadvantages: The server must trust the client timestamp. The client could send a "misleading" timestamps...

- Also mention other possible concurrency strategys, and their pros/cons
    - Save timestamps in the user session
    - Other strategies..

- How the errors are being handled in the server-side
    - Errors are being thrown as soon they come (pros/cons..)

- Following weeks:
    - **Focus on the report**
    - Finish the concurrency strategy (client side)
    - Add tests and comments

---

# Meeting 21/08/2020

* Date: 21/08/2020 16:00-16:30
* Location: Video Call
* People: Gonçalo Pestana, Luís Barros, Pedro Tereso

## Weekly Updates
- Concurrency done (Board/PopUp/Candidate Details/Request Details)
- Minor fixes to server endpoints
- Overall improvements in client
- Progress bar added

### Next Week
- Update Heroku deploy
- Deploy User management Back-Office
- Begin Final Report

[What's Left](https://github.com/luisb239/Hiring_Dashboard/wiki/What's-Left%3F)

---

# Meeting 31/08/2020

* Date: 31/08/2020 15:00-16:00
* Location: Video Call
* People: Filipe Freitas, Gonçalo Pestana, Luís Barros, Pedro Tereso

## Aliveness Problem

When the timestamp is generated on the client-side, the aliveness property can be violated.

### Proposed Solution

When a GET is done, check if the DB's timestamp is more recent that the client's one and if so, the timestamp sent to the client is the old timestamp + 1 millisecond.

### Justification to why the client generates the timestamp

Since this is an application to be used in a company domain, the server and the client's clocks will rarely be unaligned, therefore there is a lesser possibility of having a error.

## Talk about

- How to create users? What's needed? (Portal Azure) How to login?
    - Talk with the other group (Wednesday 2nd September)
- Pagination on All-Requests: From the Client to the Database
- SonarQube and display a print that shows non-critical errors
- Bring value to the interface of the application
- Drag and Drop functionality on the board page, the corresponding tools and the complexity of it
- Statistics
    - Small introduction to the tool
    - Explain all the table's fields and options
    - What was implemented by the group and what is from the library