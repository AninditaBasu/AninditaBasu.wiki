# Project Report for Google Season of Docs

## Mentors
Eric Sethna, Jason Blais, Katie Wiersgalla, Aaron Rothschild

## Project brief
In-product help text, instruction and guidance is a key for ensuring successful use of features. Join us on our community server https://community.mattermost.com to experience Mattermost and explore where we can improve our in-product text to be concise, useful and meet our goal of designing obvious, fast and forgiving experiences for global users. 

## Project plan

1. Create a UI-text style guide ✔️ 
2. Classify the strings into UI element groups ✔️
3. Review and refine the strings 
   1. Menus ✔️
   2. Action buttons ✔️
   3. Titles ✔️
   4. Help text ⏳
   5. Tooltips ✔️
   6. In-field text
   7. Message text
   8. Labels before UI element
   9. Labels after UI element
   10. Others

## Summary of work

* August 26, 2019: Proposed the guidelines for writing and reviewing in-product text. See [[GSoD'19] in-product text guidelines](https://github.com/mattermost/docs/pull/2949).
* October 17, 2019: Proposed the classification of strings into element groups.
* November 7, 2019: Classification agreed upon.

  <em><strong>--------Task 2 of project plan done-----------</strong></em> 🎉 

* December 18, 2019: Pull request was merged. Guidelines went up at [User Interface Text Guidelines](https://docs.mattermost.com/process/documentation-UItext-guidelines.html).

   <em><strong>--------Task 1 of project plan done-----------</strong></em> 🎉 

* December 19, 2019: Proposed some edits to text of menus and action buttons. See [Edits to in-product text (menus and action buttons)](https://github.com/mattermost/mattermost-webapp/pull/4555).
* January 7, 2020: Edits were merged.
* January 10, 2020: Proposed some edits to titles of windows, dialog boxes, and all. See [Edits to in-product text (titles) ](https://github.com/mattermost/mattermost-webapp/pull/4649).
* January 30, 2020: Edits were merged.
* January 31, 2020: Made edits to `defaultMessage` text in `components` affected by PR 4555. See [Edits to defaultMessage in components](https://github.com/mattermost/mattermost-webapp/pull/4802).
* January 31, 2020: Proposed edits to the text of tooltips. See [Review and refine tooltips text](https://github.com/mattermost/mattermost-webapp/pull/4803).
* February 4, 2020: edits to `defaultMessage` text for menus and action buttons merged.

## Challenges

The big challenge was, no proper style guide exists for specifically UI text, although some guidelines do occur scattered all over the place. I had to rely mainly on my experience of working with strings and messages all my tech-writing life to come up with these guidelines.

## Learning

* Learnt how to write in reStructuredText format* 
* Made my first pull request
* Resolved my first merge-conflict (and fully expected thunder and lightning to strike me dead for making a mistake)
* Became more comfortable with forks and branches

## Resources

* https://github.com/mattermost/mattermost-server
* https://github.com/mattermost/docs
* https://docs.mattermost.com/process/documentation-guidelines.html#general-guidelines
* https://github.com/mattermost/mattermost-webapp/blob/master/i18n/en.json

### Meetings

* Aug 19: Intro, project scope etc.
* Sep 19: Inputs for style guide PR