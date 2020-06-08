# Code Standards, Process, Visions, and Goals
## Overall Goal and Expectations
Our team goal is to clone the Elevationweb site and help each other learn. Our expectation is that each of us will submit a daily (M-F) standup (initially) and maintain a general understanding and desire to help one another through this process.

## Specific Goal
Create a responsive, pixel perfect, and functionally complete copy of the agency website front page.

We'll attempt to copy the design and function of the page to the best of our abilities.
If there's some function we can't copy, we'll leave a placeholder.
Also, we can add to or modify the design if we feel we can do better.
Vision
Work together, support one another, and learn from one another to finish our project.

## Process
Build-to-Learn (B2L) Process
Standups
Daily (M-F) Slack "standups" answering these three questions:

What I did today?
What I’m working on tomorrow?
Is there anything blocking my path? (ex. I need to learn x, I don’t understand y)
GitHub Issues and Project Board
We will log issues in GitHub to assign tasks and discuss issues. We'll use GitHub Projects to keep track of the overall project.

## Our Stack
HTML5
CSS3
Flexbox
Grid
Bootstrap (if needed)
JavaScript
jQuery (if needed)
Git and GitHub Process
We will host the site from the master branch. All pull requests will be merged into the staging branch and once it's determined that the changes are successful, with no additional bugs (through manual testing), the project manager will merge from the staging branch to the master branch for publication.

Each person's work will be done in their own fork and in a separate branch. Here are some helpful links regarding a similar Git process:

https://github.com/freeCodeCamp/freeCodeCamp/blob/staging/CONTRIBUTING.md#forking-the-project
https://github.com/freeCodeCamp/freeCodeCamp/blob/staging/CONTRIBUTING.md#create-a-branch
https://github.com/freeCodeCamp/freeCodeCamp/blob/staging/CONTRIBUTING.md#creating-a-pull-request
https://github.com/freeCodeCamp/freeCodeCamp/blob/staging/CONTRIBUTING.md#common-steps
Specific Contribution/Merge Process
We only merge into the staging branch. When all of us agree that staging is stable and bug-free, we'll merge the staging branch into the master branch.

Only @Cmoore and @Camper will accept pull requests and merge into staging or master.

All changes will be done in a feature branch in the contributor's private fork of the project.

The contributor will then create a pull request from the private fork into the staging branch of the main repo.

The contributor will fix any merge conflicts that may come up while the pull request is waiting to be approved.

Two team members must review and accept the code in order for the pull request to be accepted.

@Cmoore or @Camper will accept the pull request and it will be merged into the staging branch when the pull request:

meets the requirements above
satisfies the coding standards
shows that all merge conflicts have been resolved
has been reviewed and approved by at least two team members
A pull request cannot be accepted and/or reviewed by the same person that created the pull request. So, for example, @Camper's pull requests must follow this process, be reviewed by two other team members, and be accepted by @Cmoore when the pull request is ready.

# Coding Standards
## General
The core purpose of the project is to clone the site from the screenshots and not to copy/paste code from the original site. Copy/pasted code will not be accepted for merging into the staging branch.

We will use the original graphics, videos, and text where possible. (If we have time and energy, we'll replace those with our own. We'll also add a header or overaly to the site when it's finished to let site visitors know that they're on a cloned site that's part of a learning project and not something malicious.)

HTML
Large sections are separated with a comment formatted like this: <!--SECTION NAME, BUILT BY NAME-->
Small chunks of code within sections are separated with a comment formatted like this: <!--short name-->
Id names are simple and short. Long id names are formatted like this: <div id="long-id-name"></div>
Class names are simple and short. Long class names are formatted like this: <div class="long-class-name"></div>
All styles must be in the CSS file. No inline styles or <style> tag in the HTML file.
All JS must be in the JS file. No scripts in the HTML file.
CSS
Id selectors are only used for JS. Never use an id selector for CSS styles.
Class selectors are used for CSS styles.
JavaScript
Don't Repeat Yourself (DRY) code as often as possible
Variable, Function, Class, etc... names should be as semantic as possible.
DON'T DO: for (let i=...) {}; or let s=...
DO: for (let styleIndex=...){}; or let styleFinder=...
Design Specs
Mobile Phone View
Tablet View
Laptop and Larger Screen View
Main Sections Highlighted
Header Sections