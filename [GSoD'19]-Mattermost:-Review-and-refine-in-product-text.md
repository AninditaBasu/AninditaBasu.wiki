# Project Report for Google Season of Docs 2019

`Google Season of Docs` is Google's attempt to connect experienced technical writers with open-source software organisations. By doing this, they hope to raise awareness about open source among the technical writing community, and about technical documentation among the open-source community. 2019 was the first year that this project was run. Open-source organisations were asked to share techdoc project ideas. Technical writers were then asked to apply to work on these projects. The organisations then picked the writers they wanted to work with, and the work began 💻 ✍️ 🏃‍♀ 

Projects were expected to be completed within 3 months, largely. A few projects, designated as long-running ones, were for 6 months.

I worked with Mattermost on their project to review and refine in-product text. When we started, we thought it would be a 3-month project but several weeks later, we realised the work we were doing needed more time, so it was converted into a long-running project.

 📆 `Aug 7, 2019` to `Feb 24, 2020` 

* [Project brief](#project-brief)
* [Mentors](#mentors)
* [Project plan](#project-plan)
* [Work summary](#work-summary)
* [Status at project end](#status-at-project-end)
* [Challenges](#challenges)
* [Learning](#learning)
* [Resources](#resources)
* [Meetings](#meetings)
<!--* [Timesheet](#timesheet)-->

## Project brief

The brief was to review and refine in-product text, which means all of the text that someone will see on the user interface while using Mattermost. Here's a description of the project, taken from the Mattermost forum:

>In-product help text, instruction and guidance is a key for ensuring successful use of features. Join us on our community server https://community.mattermost.com to experience Mattermost and explore where we can improve our in-product text to be concise, useful and meet our goal of designing obvious, fast and forgiving experiences for global users. 

## Mentors
Eric Sethna, Jason Blais, Katie Wiersgalla, Aaron Rothschild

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



## Work summary

* Aug 26, 2019: Proposed the guidelines for writing and reviewing in-product text.
* Oct 17, 2019: Proposed the classification of strings into element groups.
* Nov 7, 2019: Classification agreed upon. <em><strong>---Task 2 of project plan done---</strong></em> 🎉 
* Dec 18, 2019: Pull request was merged. <em><strong>---Task 1 of project plan done---</strong></em> 🎉 
* Dec 19, 2019: Proposed some edits to text of menus and action buttons.
* Jan 7, 2020: Edits were merged.
* Jan 10, 2020: Proposed some edits to titles of windows, dialog boxes, and all.
* Jan 30, 2020: Edits were merged.
* Jan 31, 2020: Made edits to `defaultMessage` text in `components` affected by changes to menus and action buttons.
* Jan 31, 2020: Proposed edits to the text of tooltips.
* Feb 4, 2020: Edits to `defaultMessage` text for menus and action buttons merged.
* Feb 5, 2020: Proposed edits for help text IDs beginning with the letter A.

## Status at project end

Guidelines for writing user-interface text are live at [Mattermost Documentation: User Interface Text Guidelines](https://docs.mattermost.com/process/documentation-UItext-guidelines.html). Edits to the text of menus, action buttons, and titles are in the codebase of releases `5.19` and `5.20`.

- [x] Style guide (https://github.com/mattermost/docs/pull/2949)
- [x] Classification of strings
- [ ] Review of strings
     -  [x] Menus (https://github.com/mattermost/mattermost-webapp/pull/4555 and https://github.com/mattermost/mattermost-webapp/pull/4802)
     -  [x] Action buttons (https://github.com/mattermost/mattermost-webapp/pull/4555 and https://github.com/mattermost/mattermost-webapp/pull/4802)
     -  [x] Titles (https://github.com/mattermost/mattermost-webapp/pull/4649)
     -  [ ] Tooltips: PR in review (https://github.com/mattermost/mattermost-webapp/pull/4803)
     -  [ ] Help text: One PR is in review (https://github.com/mattermost/mattermost-webapp/pull/4830)
     -  [ ] In-field text
     -  [ ] Message text
     -  [ ] Labels

The remaining work will be taken up by a Mattermost staff; the organisation is also open to additional contributions from me.

## Challenges

The big challenge was, no proper style guide exists for specifically UI text, although some guidelines do occur scattered all over the place. I had to rely mainly on my experience of working with strings and messages all my tech-writing life to come up with these guidelines.

## Learning

* Learnt how to write in reStructuredText format 
* Made my first pull request
* Resolved my first merge-conflict (and fully expected thunder and lightning ⛈ to strike me dead for making a mistake)
* Became comfortable with forks and branches

## Resources

* [All of the project ideas (6) proposed by Mattermost](https://forum.mattermost.org/t/google-season-of-docs-2019/7136)
* [Proposed project plan](https://developers.google.com/season-of-docs/docs/participants/project-mattermost)
* https://github.com/mattermost/mattermost-server
* https://github.com/mattermost/docs
* https://docs.mattermost.com/process/documentation-guidelines.html#general-guidelines
* https://github.com/mattermost/mattermost-webapp/blob/master/i18n/en.json

## Meetings

* Aug 19, 2019: Intro, project scope etc.
* Sep 19, 2019: Inputs for style guide PR
* Feb 14, 2020: Wrap-up meeting

<!--## Timesheet

<table>
  <tr>
    <th>Task</th>
    <th>Hours</th>
  </tr>
  <tr>
    <td><i>Create style guide</i></td>
    <td>20</td>
  </tr>
  <tr>
    <td><i>Classify strings</i></td>
    <td>40</td>
  </tr>
  <tr>
    <td colspan="2"><i>Review text</i></td>
  </tr>
  <tr>
    <td align="right">Menus</td>
    <td>5</td>
  </tr>
  <tr>
    <td align="right">Action buttons</td>
    <td>3</td>
  </tr>
  <tr>
    <td align="right">Titles</td>
    <td>5</td>
  </tr>
  <tr>
    <td align="right">Tooltips</td>
    <td>8</td>
  </tr>
  <tr>
    <td align="right">Help text</td>
    <td>12...</td>
  </tr>
  <tr>
    <td align="right">In-field text</td>
    <td>-</td>
  </tr>
  <tr>
    <td align="right">Message text</td>
    <td>-</td>
  </tr>
  <tr>
    <td align="right">Labels</td>
    <td>-</td>
  </tr>
  <tr>
    <td align="right">Others</td>
    <td>-</td>
  </tr>
  <tr>
    <td><i>Total</i></td>
    <td><i>93</i></td>
  </tr>
</table>-->
