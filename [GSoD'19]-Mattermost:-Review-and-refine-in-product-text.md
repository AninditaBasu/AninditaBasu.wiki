# Project Report for Google Season of Docs 2019

`Google Season of Docs` is Google's attempt to connect experienced technical writers with open-source software organisations. By doing this, they hope to raise awareness about open source among the technical writing community, and about technical documentation among the open-source community. 2019 was the first year that this project was run. Open-source organisations were asked to share techdoc project ideas. Technical writers were then asked to apply to work on these projects. The organisations then picked the writers they wanted to work with, and the work began 💻 ✍️ 🏃‍♀ 

Projects were expected to be completed within 3 months, largely. A few projects, designated as long-running ones, were for 5 months.

I worked with Mattermost on their project to review and refine in-product text. When we started, we thought it would be a 3-month project but several weeks later, we realised the work we were doing needed more time, so it was converted into a long-running project.

 📆 `Aug 7, 2019` to `Feb 24, 2020` 

<hr>

* [The Official Report](#the-official-report)
    * [Project brief](#project-brief)
    * [Mentors](#mentors)
    * [Project plan](#project-plan)
    <!--* [Work summary](#work-summary)-->
    * [Timeline](#timeline)
    * [Status at project end](#status-at-project-end)
    * [Challenges](#challenges)
    * [Learning](#learning)
    * [Resources](#resources)
    * [Meetings](#meetings)
    <!--* [Timesheet](#timesheet)-->
* [The Fun Report](#the-fun-report)
    * [Project selection](#project-selection)
    * [Acceptance](#acceptance)
    * [Working with Mattermost](#working-with-mattermost)
    * [Conclusion](#conclusion)

> **TL; DR: My contributions are now part of five Mattermost releases: version 5.19 through 5.23.** 

<hr>

# The Official Report

Or, what I am going to submit to Google :wink:

## Project brief

The brief was to review and refine in-product text, which means all of the text that someone will see on the user interface while using Mattermost. Here's a description of the project, taken from the Mattermost forum:

>In-product help text, instruction and guidance is a key for ensuring successful use of features. Join us on our community server https://community.mattermost.com to experience Mattermost and explore where we can improve our in-product text to be concise, useful and meet our goal of designing obvious, fast and forgiving experiences for global users. 

## Mentors
Eric Sethna, Jason Blais, Katie Wiersgalla, Aaron Rothschild

## Project plan

1. Create a UI-text style guide
2. Classify the strings into UI element groups
   * Menus
   * Action buttons
   * Titles
   * Help text
   * Tooltips
   * In-field text
   * Message text
   * Labels before UI element
   * Labels after UI element
   * Others
3. Review and refine the strings 

<!--## Work summary

* Aug 26, 2019: Proposed the guidelines for writing and reviewing in-product text.
* Oct 17, 2019: Proposed the classification of strings into element groups.
* Nov 7, 2019: Classification agreed upon. ✨ <em>Task 2 of project plan done</em> 
* Dec 18, 2019: Pull request for guidelines was merged. ✨ <em>Task 1 of project plan done</em>
* Dec 19, 2019: Proposed some edits to text of menus and action buttons.
* Jan 7, 2020: Edits were merged.
* Jan 10, 2020: Proposed some edits to titles of windows, dialog boxes, and all.
* Jan 30, 2020: Edits were merged.
* Jan 31, 2020: Made edits to `defaultMessage` text in `components` affected by changes to menus and action buttons.
* Jan 31, 2020: Proposed edits to the text of tooltips.
* Feb 4, 2020: Edits to `defaultMessage` text for menus and action buttons merged.
* Feb 5, 2020: Proposed edits for help text IDs beginning with the letter A. ⏳ <em>Task 3 of project plan in progress</em> 🚶‍♀ -->

## Timeline

![timeline of the Mattermost project](https://github.com/AninditaBasu/AninditaBasu.github.io/blob/master/gsod/images/timeline.png)

## Status at project end

Briefly,
1.  Guidelines for writing user-interface text are live at ~~[Mattermost Documentation: User Interface Text Guidelines](https://docs.mattermost.com/process/documentation-UItext-guidelines.html)~~ [Mattermost Handbook: User Interface Text Guidelines](https://handbook.mattermost.com/operations/research-and-development/product/development-process/user-interface-text-guidelines). 
2.  Edits to the text of menus, action buttons, and titles are in the codebase of releases [5.19](https://twitter.com/Mattermost/status/1224747150929776645), [5.20](https://twitter.com/Mattermost/status/1232378531004416001), [5.21](https://twitter.com/Mattermost/status/1240694564630847488), [5.22](https://docs.mattermost.com/administration/changelog.html#release-v5-22-feature-release), and [5.23](https://mattermost.com/blog/mattermost-5-23-automatic-hyperlinking-to-jira-issues-and-more/).

Details:
- [x] Style guide (https://github.com/mattermost/docs/pull/2949)
- [x] Classification of strings (access-restricted GoogleDocs spreadsheet)
- [ ] Review of strings
     -  [x] Menus (https://github.com/mattermost/mattermost-webapp/pull/4555 and https://github.com/mattermost/mattermost-webapp/pull/4802)
     -  [x] Action buttons (https://github.com/mattermost/mattermost-webapp/pull/4555 and https://github.com/mattermost/mattermost-webapp/pull/4802)
     -  [x] Titles (https://github.com/mattermost/mattermost-webapp/pull/4649)
     -  [x] Tooltips: (https://github.com/mattermost/mattermost-webapp/pull/4803)
     -  [x] Help text: (https://github.com/mattermost/mattermost-webapp/pull/4830)
     -  [ ] In-field text
     -  [ ] Message text
     -  [ ] Labels

The remaining work will be taken up by Mattermost staff; the organisation is also open to additional contributions from me.

## Challenges

The big challenge was, even though there are open style guides for writing techdocs (for example, the Microsoft Manual of Style 🐾 ), there isn't any open style guide <em>specifically</em> for UI text. I had to rely mainly on my experience of working with strings and messages all my tech-writing life to come up with these guidelines.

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

<hr>

# The Fun Report

Or, what I am going to tell my fellow techwriters :satisfied:

## Project selection

When Google announced GSoD'19, I went over to look at the participating organisations and their projects. There were about 50 orgs, most with at least 2 project ideas 😅 and you could even propose your own project to an org. It took me almost a week to read through the project ideas and org expectations, and after I was done, I sat back a wee bit intimidated :confused: How do I whittle down this list to a workable one, I asked myself. Here's how:

* Some of the projects went right over my head. 'Too technical; I don't have the smarts', I told myself. 
* Some projects seemed a bit...ambitious. The GSoD timeline was 3 months or, at the most, 5 months, and if the project was to be completed within that time-frame, the org was evidently looking at either a full-time writer (not someone contributing in their free time) or an exceptionally talented writer (which I am not).

My list now had around 20 orgs. I picked about 10 projects and, during GSoD's thoughtful `Technical writer exploration phase`, when writers could discuss projects with the orgs, I interacted with the project mentors and pared the list down further. Here's how:

* Some orgs I felt a disconnect with. I know it's all a matter of perception (and such things can be totally wrong; I get that), but I felt some orgs to be too hidebound and some others to be too <em>laissez faire</em>.
* Some orgs looked fine and dandy, but during discussions I realised their projects aren't something that would enhance my learning in any material way. I'd be doing the same-old-same-old (which is exactly what I was trying to get away from when looking at GSoD'19).
* Some orgs (and their projects) were fine and dandy all through.

In the end, my list had 3 projects. I applied to all 3 (hedging my bets and all 😀).

## Acceptance

The org that I was the most keen to work on was the one that said Yes.

It was Mattermost 🎉 

Why I was keen on them? Their project ideas - they had 6 - showed they had a well thought-out plan for documentation. I could see they were serious about making their software as easy to use as possible. Also, because they're a Slack alternative.

Oh, and did I tell you I hate Slack? No? Well, part of it is me (I hate instant messaging systems as a matter of principle). The major part is because of the Slack UI. I hate the colours. Unreasonable, I know, but those neon colours on the interface, coupled with the expectation of immediate response to questions (even though the medium is supposedly asynchronous), has made me a Slack non-fan. (Yes, I know. It's people who make a medium instant or asynchronous, not the software itself. I am unreasonable that way 😑)

Mattermost is a Slack alternative. It's an <strong>`open core`</strong> Slack alternative (open source FTW!). It can be <strong>`self-hosted`</strong>, and not <em>just</em> be on some cloud server you have no control over (Slack is just SaaS). Also, Mattermost has soothing cool colours on its UI 😃 (major plus). Googling will give you technical reasons and business reasons for preferring Mattermost to Slack but here, I was going with just my heart.

So, I did a happy dance when they accepted my application 😍 

## Working with Mattermost

Is a breeze. They give you their broad expectations, and then largely leave you alone to do your work, stepping in only if you need something. Exactly the way I'd like all my managers and all my orgs to behave.

## Conclusion

Go for it, techwriters! Go for contributing to open source. You have a <em>real</em> chance of making a difference to product usage, and you also become part of a monetarily sustainable business ecosystem that's more transparent than, erm, 🙊 You learn things faster than you would have had you been exploring on your own (because now you have a timeline and access to knowledgeable people). Go for it! 