## Goal
The goal of this iteration is to improve the quality of an app by adding the end date of the poll, adding the default value of the publishing date, improving navigations, and implementing methods for Question class.
## Milestones
* Questions now have an end date.
* The publishing date now has a default value that is the current time.
* `is_published` and `can_vote` methods have been implemented.
* Write a test for `is_published` and `can_vote` methods, and these two methods have been tested.
* Navigations are now improved.
* Appearance on the result page is now improved.
## Features
* Voting is allowed between the published date and the end date, and if the end date is not set, so voting is allowed at any time.
* If going to http://localhost:8000/, it will redirect to http://localhost:8000/polls/.
* On the polls detail page, users now can click back to the list of polls to go back to the polls list page.
* On the voting results page, users now can click back to the list of polls to go back to the polls list page.
* Visitors can only vote for one time.
* Visitors can now view poll results without voting first.
## Acceptance Criteria
* Polls can vote only between the published date and the end date.
* `is_published` works correctly
* `can_vote` works correctly
* The navigation is good, if it goes to the base URL of the website, it will redirect them to the polls index page.
* The polls detail page and voting results page now have a working “Back to List of Polls” button.
* Visitors can view the results of each poll without voting first with no errors.
* The appearance of the voting results page is improved.