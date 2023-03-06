# OBOJOBO BUG SAFARI CHECKLIST

This is meant to be as close as possible to an exhaustive list of steps to follow in order to confirm that Obojobo is functioning as expected. Depending on the specific changes being implemented in any given release, this list may have additional or modified steps in order to confirm new or changed functionality.

__If anything can be added to the checklist, do so - the more complete the list is, the more confidence we'll have that Obojobo is functioning properly.__

In general, any given feature/action in Obojobo that is not directly impacted by a release can probably be expected to function properly, assuming it was fully vetted in the previous release. This checklist is intended to cover as much as possible to make sure that intentional changes to specific parts of Obojobo don't result in unintentional changes elsewhere.

Any given OboNode chunk type that can be used in the editor/viewer is expected to work in any given release. This will obviously not apply if a chunk type is being changed in a release, in which case that particular chunk type should be tested thoroughly in addition to the regular checklist.

Several things should be monitored while going through the checklist:
- Terminal output, to make sure there are no unexpected server-side issues.
	- React rendering especially should not result in any errors or warnings.
- The browser console, to make sure there are no unexpected client-side issues.
- The development database in Postico, to make sure data is being written as expected.

New or changed features should also be checked in multiple browsers (Chrome, Firefox, Safari, Edge) to make sure that everything looks and functions properly in the major browser options.

## RUNNING LOCALLY:
- [ ] Clone the repo to a fresh folder or finish/stash all other work and check out/pull the most recent commit of the latest dev branch.
- [ ] Run `yarn clean` to clear out all old installed dependencies then `yarn` to install all current dependencies.
- [ ] Run `yarn db:rebuild` to clear out the database and run all migrations.
	This will necessarily destroy everything currently in the database.
	If you need any data to persist, make sure to export it beforehand and import it later.
	Modules can be rebuilt by saving a copy of their JSON or XML and inserting it into the appropriate editor later.
> NOTE: If any migrations were added in the release being tested, make sure the `down` for those migrations works properly, and also that running the `up` again manually works as well.
- [ ] Run `yarn dev` to start the local dev processes.


### Dev Utils:
- [ ] Visit https://localhost:8080/dev. Make sure the dev utils page appears. Since no users exist, all of the LTI tools should be disabled.
- [ ] Use the user management tools to create a new test instructor and a new test learner. It's recommended to make multiple users of both types, but this can be done at any time as needed.
First and last name values can be whatever you want, just make check the records created in the `users` table in the database to make sure they match your inputs along with the assumed defaults.
	- Usernames and e-mail addresses will follow a pattern where `role` will be 'instructor' or 'learner' depending on the type of user and `id` will match the user's ID in Obojobo.
		- Usernames: `sis:tst{role}{id}`.
		- E-mail addresses: `test_{role}_{id}@obojobo.com`.
	- Roles will be single-value arrays based on the type of user - `{Instructor}` for instructors and `{Learner}` for learners.
	- First and last names will match the values you provide.
	- [ ] Make sure that the page refreshes after creating a new user, and that all user selection drop-down elements on the page contain all options.
- [ ] Add each of the six individual permissions to a test instructor user and verify that the user's corresponding row in the `user_perms` table is updated accordingly.
- [ ] Remove each of the six individual permissions from the same user one at a time and make sure the user's corresponding row in the `user_perms` table is updated accordingly.
	- Users with no explicitly granted permissions will not have a row in the `user_perms` table, unless the user previously had an explicitly granted permission which was then removed - in which case a user with no explicit permissions would simply have an empty array in the `perms` column.
	- Most of the existing permissions are implicit based on a user's role, but two - `canViewStatsPage` and `canViewSystemStats` can only be given to a user manually.
	We'll check that these permissions work properly later.

Note that the `Select module` drop-down selection will contain every module created by every user. It's best not to make too many, or the list may get too large to be usable. When creating new modules as instructor users, make sure the `Select module` list grows as expected.

__Unless otherwise indicated, all remaining actions will load pages in a new tab. Unless otherwise indicated, new browser tabs opened by any of the following steps can be closed after checking results.__

#### LTI Course Nav:
- [ ] Select a student user and click the 'Go' button. Make sure the selected user is logged in and a 'Not Authorized' page is loaded.
	- Also check the server logs for a 'Not Authorized' info message - usually this will be accompanied by a 'Missing required current user or perms.' error message.
- [ ] Select an instructor user and click the 'Go' button. Make sure the selected user is logged in and the Dashboard page is loaded, showing no modules if the user is new/hasn't had anything shared to it yet.
	- [ ] Hover over the name/avatar image of the logged in user to make sure the 'Log Out' link appears. Click it. Make sure the user is logged out but that the URL does not change, which should load a 'Not Authorized' page.
		- Also check the server logs for an 'Error: Login Required' info message along with the typical 'not authorized' messages.

__All pages loaded by the LTI Resource Selection tool will appear in the provided `iframe` instead of in a new browser tab.__
#### LTI Resource Selection:
- [ ] Select a student user and click the 'Go' button. Make sure the selected user is logged in and a 'Not Authorized' page is loaded.
	- [ ] While still logged in as a student, in the iframe, click the 'Dashboard' link to make sure it results in a 'Not Authorized' page.
	- [ ] While still logged in as a student, in the iframe, click the 'Module Library' link to make sure the 'Community Collection' (listing only the single 'Obojobo Example Document' module in local dev) page loads properly.
- [ ] Select an instructor user and click the 'Go' button. Make sure the module next embedder interface appears.
	Follow the instructions below, making sure the selected user is logged in.

##### Module Embedder
- [ ] Open the 'Personal Library' option. Make sure the dialogue indicating that you have no modules appears.
- [ ] Click both 'create a new module' buttons to make sure they both open the dashboard in a new tab. Close that tab.
- [ ] Click the 'Back' button, then click the 'Community Collection' option. Make sure the Obojobo Example Document module appears in the list.
- [ ] Click 'Create a New Module' to make sure the dashboard opens in a new tab. Close that tab.
- [ ] Make sure the filter works by entering the letter 'Z' to make sure the 'no modules' result appears. Clear the search input to make sure the search filter is cleared.
- [ ] Bring up the filtered results again as before by providing the letter 'Z'. Click the 'Refresh' link to make sure the filter is cleared.
- [ ] Open the 'Preview' link to make sure the student view of the example document opens in a new tab in preview mode. Close that tab, check the viewer later.
- [ ] Back in the embedder, click the 'Embed' button to make sure the transition to the pre-embed state works.
- [ ] Click the 'Cancel' link to make sure canceling an embed works.
- [ ] Click the 'Embed' button again, this time click the 'Finish' link. Make sure the embed screen works and is followed up by a 'Resource selected' screen with correct URLs.

__Instructions will assume the 'Obojobo Example Document' module is selected. Unless otherwise indicated, new browser tabs opened by any of the following steps can be closed after checking results. It's recommended that additional modules be created to make sure this tool performs properly for more than just the example module, but the specific instructions pertaining to assessments etc. will obviously change per module.__
#### LTI Assignment:
- [ ] Select an instructor user and click the 'Go' button. Make sure it opens the selected module in a new tab in preview mode.
	Make sure appropriate data is written to the `launches` and `visits` tables.
- [ ] Select a student user and click the 'Go' button. Make sure it opens the selected module in a new tab.
	- [ ] Go through the assessment and submit it.
	Make sure appropriate data is written to the `assessment_scores`, `attempts`, `attempts_question_responses` and `lti_assessment_scores` tables.
	__It may help to create your own module/assessment for use in this step, since the data may be more recognizable.__
- [ ] Select a student user, change the value of the `LMS course ID` field to 'test1', make sure the `Score import enabled` checkbox is __unchecked__ and click the 'Go' button. Make sure the maximum number of assessment attempts are still remaining (three attempts for the example module).
	- [ ] Go through the assessment, intentionally score less than 100% before submitting.
- [ ] Select the same student user as in the last step, change thevalue of the `LMS course ID` field to 'test2', make sure the `Score import enabled` checkbox is __checked__ and click the 'Go' button.
	Make sure it displays a 'Score Import Available' prompt. Click 'OK' and start an assessment. Make sure it displays an 'Import Score or Start Attempt' prompt. Click the button to import the score. Make sure the 'Import Score' value is equal to your highest attempt.
	Make sure it sets attempts remaining to 0. Make sure a 'Import already used' prompt appears if trying to take the assessment again.
	Make sure a row is written to the `attempts` table with expected contents, including the correct value in the `imported_attempt_id` field.

__The easiest way to get to the module dashboard is to select an Instructor user and click the 'Go' button under 'LTI Course Nav' in the [dev utils](https://localhost:8080/dev) - or you can follow [this link](https://localhost:8080/lti/dev/launch/course_navigation?resource_link_id=course_1).__
### Dashboard:
#### Recent Mode
By default, the dashboard should also load into 'recent' mode - only the most recently five updated modules will appear and there will be no module filtration or sorting options.
- [ ] When first visiting the dashboard, make sure the 'My Recent Modules' area is empty (assuming you didn't create any new modules as the selected user when testing the LTI in the dev utils). Make sure there are no module filter/sort options. Make sure the 'My Collections' area is empty.
- [ ] Hover over the 'New...' button and make sure it expands to show the 'New Collectin', 'New Module', 'New Tutorial', and 'Upload...' options.
- [ ] In the expanded 'New...' button, click the 'New Module' nested button and make sure it creates a new template module named 'My Obojobo Module Title'. Click this new module, then click the 'Edit' button to open the visual editor in a new tab. Make sure the new module only has the default first page content and assessment. Close that tab, check the visual editor later.
- [ ] In the expanded 'New...' button, click the 'New Tutorial' nested button and make sure it creates a new tutorial module named 'Obojobo Visual Editor Tutorial'. Click this new module, then click the 'Edit' button to pen the visual editor in a new tab. Make sure the new module contains the expected visual editor tutorial content. Hover over 'File', then the 'Download' option in the expanded menu. Click both 'XML Document' and 'JSON Document' to download the XML and JSON files describing the tutorial module for use in the next step, then close that tab.
- [ ] In the expanded 'New...' button, click the 'Upload...' nested button and provide it with the JSON file downloaded in the previous step to make sure it creates a new instance of 'Obojobo Visual Editor Tutorial'. Edit this new instance to make sure it's identical to the original. Follow the same process, but provide the XML file downloaded in the previous step.
- [ ] Click any one of the four modules you should now have (or make some more, if you want) to select that module. An unchecked checkbox should display in the top left corner of the module component. Click that checkbox to make sure the dashboard switches to 'group select' mode and the module you clicked is automatically selected.
- [ ] Click the same module to deselect it. Make sure the dashboard automatically leaves 'group select' mode.
- [ ] Select any module and click that module's check box to enter 'group select' mode again. Click any other module to make sure both modules are selected and that the text '1 Module Selected' in the gray box at the top of the dashboard changes to '2 Modules Selected'.
- [ ] Click the purple 'X' to the right of the 'Delete All' button to make sure all modules are deselected and the dashboard leaves 'group select' mode.
- [ ] Hold down the Shift key and click any one of the four modules. Make sure this automatically switches the dashboard to 'group select' mode and selects the module you clicked and all modules to the left of that module. Click the purple 'X' to the right of the 'Delete All' button to leave 'group select' mode.
- [ ] Hold down the Shift key and click the leftmost module to select it and automatically enter 'group select' mode. Hold down the Shift key and click the rightmost module to make sure it is added to the group selection along with all modules between it and the first module. Click the purple 'X' to the right of the 'Delete All' button to leave 'group select' mode.
- [ ] Select the second module from the left, then click the check box to enter 'group select' mode. Select the third module from the left, then click the 'Delete All' button to make sure a confirmation prompt appears and indicates the correct number of modules.
- [ ] Type 'DELETE' into the confirmation prompt and click the 'OK' button. Make sure that the two selected modules are deleted.
- [ ] Create modules until you have more than five. Make sure the 'All Modules' button does not appear until you have six or more modules. Make sure the 'All Modules' button appears as soon as you have six modules.
- [ ] Click the 'All Modules' button. Make sure the URL changes from `.../dashboard` to `.../dashboard/all`. Make sure 'My Recent Modules' changes to 'My Modules'.
#### All Mode
- [ ] Type the word 'Title' into the filter to make sure only the module named 'My Obojobo Module Title' is still showing in the list.
- [ ] Delete the contents of the filter input to clear the filter. Make sure all modules show in the list.
- [ ] Click the first module in the list, then click the 'Edit' button. In the visual editor, click the module's title to start editing it, then change the module title to 'Module A' and press Enter to save it. Close that tab, then (without refreshing the dashboard) follow the same steps for the second module but change its title to 'Module B'. Refresh the dashboard page to make sure the module titles update correctly.
- [ ] Select 'Alphabetical' from the list of sort options on the right and make sure the modules are sorted with 'Module A' first and 'Module B' second.
- [ ] Select 'Last Updated' from the list of sort options on the right side and make sure the modules are sorted with 'Module B' first and 'Module A' second.
- [ ] Select 'Newest' from the list of sort options on the right side and make sure the modules are sorted with 'Module A' first and 'Module B' second.
- [ ] Create a new tutorial. Click the new tutorial module to open the module menu, then click the Preview button. Make sure this opens the tutorial module in preview mode in a new tab. Close that tab, check the viewer later.

> Note: Module access area begin. There have been a lot of changes to module access recently and this part needs to be rewritten and embellished to check all the new permutations.
- [ ] Click the tutorial module to open the module menu, then click the Share button. Make sure the only listed user with access to the module is the currently logged-in user, ending in '(me)'.
	- [ ] In order to properly test module sharing, it will be necessary to create one or two more instructor users.
- [ ] Still in the module access window, click the Add People button. Enter 'test' into the search field and make sure the search results include the currently logged in user (ending in '(me)') and all other created instructor users.
- [ ] Still in the 'Find Users to Share With' window, click the Select button for one of the other instructor users to make sure the module is shared with that user, and that the 'Find Users to Share With' window closes automatically.
	- [ ] In a separate browser (or an incognito window), log into the dashboard as the selected user and make sure the module is accessible for both users. Keep this window open for now.
- [ ] Still in the module access window (as the first user), click the 'x' to the right of the previously selected user to make sure access is removed from the user.
	- [ ] In the separate window, logged in as the second user, reload the dashboard to make sure the module is no longer accessible. Keep this window open, we will use it to check a few other things in upcoming steps.
- [ ] Still in the module access window (as the first user), click the 'x' to the right of the current user (ending in '(me)') to make sure a confirmation prompt appears. Click the Cancel button to make sure the confirmation prompt is dismissed and no changes are made.
- [ ] Still in the module access window, click the 'x' to the right of the current user (ending in '(me)') to make sure a confirmation prompt appears. Click the OK button to make sure the module settings window is closed and that the module is removed from the dashboard.
> NOTE: Module access area end.

- [ ] Create a new module, then click that module. Click the 'More...' button at the bottom of the module menu to make sure the full 'Module Options' dialog appears.
- [ ] In the full module options dialog, make sure the Preview, Edit, and Share buttons do the same things as their corresponding buttons in the abbreviated module menu.
- [ ] Still in the full module options dialog, click the Download JSON button to make sure a JSON file is generated for the module and downloaded.
- [ ] Still in the full module options dialog, click the Download XML button to make sure a XML file is generated for the module and downloaded.
- [ ] Still in the full module options dialog, click the Public Page button to make sure the public page for a module is opened in a separate tab.
- [ ] Still on the public page, copy the URL for this public page and visit the same url in the separate window where the second instructor user is logged in. Make sure the 'Copy this module' button is disabled for this user.
	- [ ] You can close this window now, we no longer need it.
- [ ] Still on the public page, click the 'Copy this module' button to make sure the page is redirected to the dashboard and a copy of the module is created and available - if the module's title was 'My Obojobo Module Title', the new module's title should be 'My Obojobo Module Title Copy'. Close that tab.
- [ ] Still in the full module options dialog, click the Delete button to make sure a confirmation dialog appears. Click the Cancel button to make sure the deletion process is cancelled.
- [ ] Still in the full module options dialog, click the Version History button to make sure the version history dialog appears. Make sure that there is only a single version available. Click the purple 'x' in the top right corner to make sure both the version history dialog and the full module options dialog close. The version history dialog will be revisited later.
- [ ] Click the first module in the list, then click the 'More...' button at the bottom of the module menu to open the full module options dialog.
- [ ] Still in the full module options dialog, click the Assessment Stats button to make sure the Assessment Scores dialog appears. Make sure the default 'Showing' selection is 'Final Assessment Scores', and that the list on the right side only shows the text 'There are no records to display'.
- [ ] Still in the assessment stats dialog, click the purple 'x' in the top right corner to make sure both the assessment stats dialog and the full module options dialog close. The assessment scores dialog will be revisited later.
- [ ] Click the first module in the list, then click the 'More...' button at the bottom of the module menu to open the full module options dialog.
- [ ] Still in the full module options dialog, click the Delete button. Click the OK button in the confirmation dialog to make sure all dialogs are closed and the module is no longer visible in the dashboard. Refresh the dashboard to make sure the deleted module is still not visible.

#### Version History

In order to make sure the version history dialog is working, it's necessary to make a few changes to the module in order for the dialog to populate with versions.

- [ ] Click the first module in the list, then click the 'Edit' button. In the visual editor, click the module's title to start editing it, then change the module title to 'First Revision' and press Enter to save it.
- [ ] Still in the visual editor, click the module's title to start editing it, then change the module title to 'Second Revision' and press Enter to save it.
- [ ] Still in the visual editor, click the module's title to start editing it, then change the module title to 'Third Revision' and press Enter to save it. Close that tab.
- [ ] Refresh the dashboard to make sure the first module in the list is now named 'Third Revision'. Click the first module in the list, then click the 'More...' button at the bottom of the module menu to open the full module options dialog.
- [ ] Still in the full module options dialog, click the Version History button. Make sure there are now four versions, sorted in descending order by revision date. Make sure the top revision has the 'Latest Version' tag. Make sure the content visible in the right side has 'Third Revision' as the module title.
- [ ] Still in the version history dialog, click the arrow to the right of 'Version History' in the top left to make sure the version history list collapses. Hover over the hamburger icon to make sure it turns into an arrow, then click that arrow to make sure the version history list expands.
- [ ] Still in the version history dialog, click the list item tagged 'Version 3' and make sure the content in the content visible in the right side changes to the third version - if copying these instructions, the module title should be 'Second Revision'.
- [ ] Still in the version history dialog, click the list item tagged 'Version 2' and make sure the content in the content visible in the right side changes to the third version - if copying these instructions, the module title should be 'First Revision'.
- [ ] Still in the version history dialog, click the list item tagged 'Version 1' and make sure the content in the content visible in the right side changes to the third version - if copying these instructions, the module title should be the original module title (if copying these instructions, it was a copy of a new module - so the title should be 'My Obojobo Module Title Copy').
- [ ] Still in the version history dialog, with the item tagged 'Version 1' still selected, click the 'Restore this version' button in the top right to make sure a confirmation dialog appears.
- [ ] Still in the version restoration confirmation dialog, click the Cancel button to make sure the version restoration process is canceled properly.
- [ ] Still in the version history dialog, with the item tagged 'Version 1' still selected, click the 'Restore this version' button in the top right to return to the version restoration confirmation dialog.
- [ ] Still in the version restoration confirmation dialog, click the 'Yes - Restore' button to make sure the version restoration process works properly. This should automatically close the confirmation dialog and add a new version to the top of the list on the left side with a 'Restored' tag next to the 'Latest Version' tag. The content visible in the right side should match the content of 'Version 1'. Close the version history dialog.

__In order to properly test assessment stats, it will be necessary to create several more learner users. Do this before moving on. It's also recommended that the instructor user be logged into the dashboard in a separate window to avoid constantly returning to the dashboard after going through an assessment with another learner.__
#### Assessment Stats

- [ ] Log into the dashboard as an instructor user and create a new module. It's recommended that this module have a straightforward assessment so the following tests are quicker.
- [ ] Using the `LTI Assignment` dev utility, select any learner user and the newly created module and click the 'Go' button without changing any other defaults. Finish the assessment, but intentionally score less than 100%.
- [ ] As the instructor who owns the module, reach the Assessment Stats menu for the selected module - it should list the learner's first attempt, and their score.
- [ ] In the dev utils, select the same learner user as before and click the 'Go' button without changing any other defaults. Take the assessment again, but this time intentionally score 0%.
	- [ ] In the assessment stats panel, the value for that learner in the 'Final Assessment Score' column should be unchanged.
- [ ] Visit the module with the same learner again and take the assessment one more time - this time score 100%.
	- [ ] In the assessment stats panel, the value for that learner in the 'Final Assessment Score' column should now read 100.
- [ ] In the dev utils, select the same learner user as before, change the value of the `LMS course ID` field to 'test' and click the 'Go' button. Take the assessment again, but intentionally score less than 100%.
	- [ ] In the assessment stats panel, there should now be two rows for that learner, with two different scores.
		- [ ] Click the `Include advanced fields` checkbox on the left side of the window. This will list additional LTI launch data related to each assessment attempt - the previous steps' row should have a value of 'obojobo-dev-resource-id' in the `Resource Link ID` column, the most recent attempt should have a value of 'test'.
- [ ] In the dev utils, select the instructor user who created the module and click the 'Go' button without changing any other defaults. Complete the assessment with any score.
	- [ ] In the assessment stats panel, click the 'Include preview attempt data' checkbox on teh left side of teh window. This should list the attempt just made in preview mode along with the other completed attempts by learner users.

NOTE: I currently have no idea what qualifies an attempt as 'incomplete' - you'd think it would just mean starting an assessment but not submitting an attempt at the end, but that's not the case. It doesn't include non-passing attempts, either. It doesn't look like there's anything you can do that would make extra rows show up whtn the 'Include incomplete attempt data' checkbox is toggled on.


__It's assumed at this point that all additional permissions have been removed from (or were never added to) any instructor users.__
### Stats Page

- [ ] Make sure an instructor user is logged in then visit https://localhost:8080/stats in the browser. Make sure this results in a 'Not Authorized' page.
- [ ] Add the `canViewStatsPage` permission to the same instructor user in the dev tools.
- [ ] Make sure the same instructor user is logged in then visit https://localhost:8080/stats in the browser. Make sure this loads the Stats page.

The modules listed on this page will vary depending on prior creations/modifications/deletions. If following the checklist closely, there should probably be five items in the list. The important thing is to make sure that it's not displaying deleted modules.

- [ ] Make sure the page lists all non-deleted modules.
- [ ] Make sure the data listed for the modules is correct - generally if it's right for one of them, it should be right for all of them.
- [ ] Create a new module in the dashboard, then reload the stats page and make sure the new module appears in the list.
- [ ] Change the new module's title to 'New Title for Stats Panel', then reload the stats page and make sure the module's title is correct and that it lists the module's revision count as '2'.
- [ ] Click the 'Open Preview' link for the Obojobo Example Document module to make sure it opens the example module in preview mode in a new tab. Close that tab.
- [ ] Make sure the filter works by entering the letter 'Z' to make sure the 'There are no records to display' result appears. Clear the filter input to make sure the search filter is cleared. Make sure the 'Modules (0 Results)' text updates accordingly as well.
- [ ] Make sure the filter works by entering the letter 'N' to make sure the 'New Title for Stats Panel' and 'Obojobo Example Document' modules are the only two visible (or any other modules with the letter 'n' in the title or the draft ID). Make sure the 'Modules (2 Results)' text updates accordingly as well. Leave this filter in place for now.
- [ ] Notice the check boxes on the left side of the list - one for each list item and one at the top. Notice also the purple button under the list reading 'Load stats for 0 selected modules.', which should be disabled and do nothing when clicked. Click the topmost check box to make sure all check boxes are checked and the 'Modules (2 Results)' text is replaced with '2 items selected'. Make sure also that the purple button under the list now reads 'Load stats for 2 selected modules.'
- [ ] Clear the filter input to make sure all modules are now visible in the list, and that the two previously selected modules remain selected.
- [ ] Click the 'Load stats for 2 selected modules.' button. Since one of the selected modules (Obojobo Example Document, in this case) has assessment statistics, those should now display in the assessment stats area at the bottom of the page. It should contain more data than the dashboard version of the assessment stats dialog, but otherwise function identically.


### Visual Editor

There's honestly so much to do in the visual editor it feels like it's going to be a real struggle to check it all. I'm not sure it even makes sense to try. Maybe this is a section we could embellish later, but in general maybe it's okay to expect the editors to just work, and only really scrutinize parts that are being added or modified in the current release.

- [ ] Create a new module and then start editing that new module.
- [ ] Hover over the module title at the top of the page (currently 'My Obojobo Module Title'). Make sure the outline of the text input is visible.
- [ ] Click the module title. Change it to 'Test Module Title' and press the Enter key to make sure it saves the module.
- [ ] Click the module title. Change it to 'New Module Title' and click anywhere outside the title input field to make sure it saves the module.
- [ ] Click the module title. Change it to 'Final Module Title' and press the Tab key to make sure it saves the module and displays the hidden 'Skip to Editor' button.
- [ ] With the 'Skip to Editor' button still displayed and focused, press the Enter key to make sure the cursor is moved to the top of the editor.
- [ ] Click the module title and press the Tab key to bring up the 'Skip to Editor' button again, then press the Space key to make sure the cursor is moved to the top of the editor.
- [ ] Click the module title and press the Tab key to bring up the 'Skip to Editor' button again, then press the Tab key repeatedly to make sure each item on the page is highlighted in tab order. The 'File' heading should expand into seven options which should be reached individually prior to the 'Edit' heading, for example.

### Module Library

In general the module library page can be expected to work properly, but in order to make sure the module filter on the page works properly multiple modules will have to be added manually to the 'Community Collection' collection in the database so they appear on the page.

- [ ] Make sure the module filter hides modules that do not have names containing the provided filter text.
