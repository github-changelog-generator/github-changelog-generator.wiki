## Basic Usage

It's really simple!

If your `git remote origin` refers to your GitHub repo, then either…
    - run `github_changelog_generator` in your project folder; OR
    - run `github_changelog_generator  github_username/github_project` from anywhere

You’ll get a pretty, markdown-formatted `CHANGELOG.md` file.


## Additional options:

- **user [USER]**

    Username of the GitHub repo's owner
    - `github_changelog_generator -u github_username`

- **project [PROJECT]**

    Repo name on GitHub
    - `github_changelog_generator -u github_username -p github_project`

- **token [TOKEN]**

    To make more than 50 requests per hour, your GitHub token is required.
    - `github_changelog_generator --token 1234567890abcdef`

- **date-format [FORMAT]**

    Date format.

    Default: `**%Y-%m-%d** = (2015-06-11)` 

    For example, you can use US date format like this:
    - `github_changelog_generator --date-format "%m/%d/%Y"` It will output (11/06/2015)

- **output [NAME]**

    Output filename. 

    Default: **`CHANGELOG.md`**

    - `github_changelog_generator --output My_change_log_name.MD`

- **[no-]issues**

    Include closed Issues in changelog.

    Default: **true**

- **[no-]issues-wo-labels**

    Include closed Issues without labels in changelog.

    Default: **true**

- **[no-]pr-wo-labels**

    Include Pull Requests without labels. 

    Default: **true**

- **[no-]pull-requests**

    Include Pull Requests.

    Default: **true**

- **[no-]filter-by-milestone**

    Use Milestones to detect when an Issue was resolved.

    Default: **true**

- **[no-]author**

    Add author of Pull Request in the end. 

    Default: **true**

- **unreleased-only**

    ONLY include unreleased, closed Issues.

- **[no-]unreleased**

    Include unreleased, closed Issues. 

    Default: **true**

- **unreleased-label [label]**

    Include unreleased, closed Issues with `[label]`.

    Default: **true**

- **[no-]compare-link**

    Include compare link (Full Changelog) between older version and newer version.

    Default: **true**

- **include-labels**

    x,y,z      Only include Issues with the specified labels.

    Default: **'bug,enhancement'**

- **exclude-labels**

    x,y,z      Exclude Issues with the specified labels.

    Default: **'duplicate,question,invalid,wontfix'**

- **bug-labels**

    x,y,z      Always include Issues with the specified labels in "Fixed bugs".

    Default: **'bug,Bug'**

- **enhancement-labels**

    x,y,z      Always include Issues with the specified labels in "Implemented enhancements".

    Default: **'enhancement,Enhancement'**

- **issue-line-labels**

    Add a list of bracket-enclosed labels after the Issue. E.g.
 
   `Update README.md to include new stuff #213 [Documentation][Enhancement]`

    Default: **false**

- **between-tags**

    x,y,z      Only generate items between specified tags.

- **exclude-tags**

    x,y,z      Exclude specified tags.

- **max-issues [NUMBER]**

    Max number of issues to fetch from GitHub.

    Default: **unlimited**

- **github-site [URL]**

    The Enterprise Github site on which your project is hosted.
    - `github_changelog_generator --github-site http(s)://[hostname]`

- **github-api [URL]**

    The enterprise endpoint to use for your Github API.
    - `github_changelog_generator --github-api http(s)://[hostname]/api/v3`

- **simple-list**

    Create simple list from Issues and Pull Requests. 

    Default: **false**

- **future-release [RELEASE-VERSION]**

    Put unreleased changes in the specified release number.

    This will replace `Unreleased` section with the specified tag. 
    Handy for generating change logs **before** tagging.

- **[no-]verbose**

    Run verbosely.

    Default: **true**

- **version**

    Print version number.

- **help**

    Displays help.