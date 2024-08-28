# Iteration 2 plans

## Goals
For the second iteration of ku-polls, the goal of the iteration aims to improve page navigation as well as add an end\
date feature to polls, where when a poll reaches it's end date the poll can no longer be voted on but results can still be viewed.\
Poll votes will now be restricted to one vote per user. Security will also be improved by externalizing configuration data.
## Milestones
1. Pages have working buttons such as a "previous page" button to help navigate the page.
2. Poll questions now have an end date which prevents polls from receiving votes (but results can still be viewed).
3. Main index page is more readable and better organized.

## Features
1. Pages have buttons for page navigation using a base template
2. Visitors can vote on polls only once.
3. When a user accesses the base URL they are redirected to the /index page.
4. When a user tries to access a poll that does not exits or is not published, \
they are returned to the index page with an error message.
5. Each poll has an end date which stops users from submitting additional votes.
6. Buttons for accessing a poll's voting page and it's result page.

## Acceptance criteria
1. The website displays poll questions and users can only vote on polls which have not reached the end date.
2. The website correctly displays navigational buttons and the buttons have a uniform template.
3. Polls that have concluded can only have their votes viewed.
4. Users who access invalid polls (poll has ended or otherwise) are redirected to the index page with an appropriate message.
5. Unit tests are created for new methods.
6. The main index page has different buttons for voting on polls and for viewing poll results for each poll.