Mole's survey feature is designed for compatibility with Qualtrics, but in theory, should be usable with any sort of survey site. Mole passes on each user's condition number and username to the survey site so that CSV's of gameplay can be combined with survey data.

_This page will describe how to create surveys in Mole and in Qualtrics that work together._

## Creating a Qualtrics Survey

Navigate to Qualtrics. Click on create project in the upper right hand side of the page.

![Create a New Project](https://github.com/the-mikedavis/mole/blob/master/images/create_project.png)

Select any sort of project from the list. Research Core is the most basic survey.

![Available Projects](https://github.com/the-mikedavis/mole/blob/master/images/open_projects.png)

Choose a name and begin editing. Once the survey's editor has opened, click `Survey Flow`.

![Survey Flow](https://github.com/the-mikedavis/mole/blob/master/images/survey_flow_button.png)

Now we want to import the data from the `mole` app. We want to listen for the `condition` and `username` fields that will come in any time a user is sent to this survey. Click `Add a New Element Here` and then `Embedded Data`.

![Embedded Data](https://github.com/the-mikedavis/mole/blob/master/images/embedded_data_element.png)

Fill out two fields (just start typing; hit enter to open a new field): one for `username` and one for `condition`.

![Embedded Fields](https://github.com/the-mikedavis/mole/blob/master/images/embedded_information.png)

Now our survey has that information!

### How to Use the Imported `username` and `condition` fields.

You probably want to ask certain questions to only those users who will receive feedback and other questions to those who won't. Or maybe you want to pre-test users in the ugly-duckling group about their prior training. You can do that by using `condition` and creating a branch element.

In the `Survey Flow` tab, click `Add a New Element`. Add a `Branch Element`.

![Branch Element](https://github.com/the-mikedavis/mole/blob/master/images/if_branch_element.png)

Check `Embedded Data` from the dropdown list. Now say that we wanted to ask questions only to users who will be receiving feedback. Remember that the conditions are

- `0` abcd learning and feedback
- `1` abcd learning and no feedback
- `2` duckling learning and feedback
- `3` duckling learning and no feedback
- `4` no learning (control) and feedback
- `5` no learning and no feedback

So we're looking for the even condition numbers. We can construct an `if` block that catches those like so:

![Even numbered if block](https://github.com/the-mikedavis/mole/blob/master/images/even_condition_number.png)

Now we can `Add a New Element` under the branch, select `Question Block` and ask the questions only to the feedback group. Click on `Save Flow` and you're good to go.

### Using Imported Data in Questions

Say that you want to address the user by username. You can include embedded data in the questions or answers like so. Edit a question in the main editing screen. When you select the question or answer text, you'll have an option on the text box called `Piped Text`.

![Piped Text](https://github.com/the-mikedavis/mole/blob/master/images/piped_text.png)

Click on that, select `Embedded Data` from the drop-down list, and enter the `username` field and hit insert. Now when a user visits that question in the survey, they'll see their username!

> One last note: when the survey concludes, redirect the participant to the `/play` endpoint of mole (e.g. `https://mole.mcarsondavis.com/play`). This will send them to their learning page.

# Creating a Survey in `mole`

Now that we have a survey in Qualtrics. We want to create a survey in `mole` so we can track the progress of the users. Go to the mole site and log in using an admin account. The navigation bar will change so you see the surveys tab. Click on that.

![Admin Navigation](https://github.com/the-mikedavis/mole/blob/master/images/admin_navigation.png)

Now create a new survey by clicking `New Survey`. This will give you a few fields.

- `slug` this is the "name" of the survey. It's a way of identifying the survey and also plays an important role in creating the link to the survey. Once the survey is created, users will be able to join it by going to the `/join/<slug>` endpoint of the app (e.g. `https://mole.mcarsondavis.com/join/mysurvey` if the slug is `mysurvey`).
- `prelink` the users are redirected to this link _after_ they consent to the survey terms and _before_ they begin learning and playing.
- `postlink` the users are redirected to this link automatically after they finish all four sets.
- `force` if you want _all_ the users to have a certain condition, you can set that here. Otherwise, leaving it on `Random Choice` will give even cell sized random conditions to all participants.

> If you leave `prelink` or `postlink` blank, the user won't redirect, but all other survey features will still work. If you don't want to have a pre-survey test, for example, you can leave the `prelink` blank. If you don't want to use external surveys at all, leave both blank!

![New Survey](https://github.com/the-mikedavis/mole/blob/master/images/new_survey.png)

Once users do the survey, you'll be able to see their scores in the page for that survey.

![Done Survey](https://github.com/the-mikedavis/mole/blob/master/images/done_survey.png)

Click download to get them as a CSV. The CSV's are organized so that images are columns and usernames are rows. The image columns are sorted so that each consecutive set is shown in order. I.e. all image names of set 1 are shown, then set 2, etc..