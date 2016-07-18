## Basic Usage
**It's really simple**: 

- If your **git remote** 

    `origin` refers to your GitHub repo, then just go to your project folder and run:

        github_changelog_generator

-  or from anywhere:
    - `github_changelog_generator  github_username/github_project`
     
As output you will get `CHANGELOG.md` file with pretty *Markdown-formatted* changelog.


## Additional options:
- **user [USER]**                

    Username of the owner of target GitHub repo
- **project [PROJECT]**          

    Name of project on GitHub
    Just convenience options to specify user/project:
    - `github_changelog_generator -u github_username -p github_project`


- **token [TOKEN]**              

    To make more than 50 requests per hour your GitHub token is required.

    To make more than 50 requests per hour your GitHub token is required.
    - `github_changelog_generator --token 1234567890abcdef`
        

- **date-format [FORMAT]**       

    Date format. Default is %Y-%m-%d

    Date format. Default is %Y-%m-%d = (2015-06-11). For example you can use US date format like this:
    - `github_changelog_generator --date-format "%m/%d/%Y"` It will output (11/06/2015)

- **output [NAME]**              

    Output file. Default is CHANGELOG.md

    Default name is CHANGELOG.md that will placed in current folder. you can specify your name by:
    - `github_changelog_generator --output My_change_log_name.MD`


- **[no-]issues**                

    Include closed issues in changelog. Default is true
- **[no-]issues-wo-labels**      

    Include closed issues without labels in changelog. Default is true
- **[no-]pr-wo-labels**          

    Include pull requests without labels in changelog. Default is true
- **[no-]pull-requests**         

    Include pull-requests in changelog. Default is true
- **[no-]filter-by-milestone**   

    Use milestone to detect when issue was resolved. Default is true
- **[no-]author**                

    Add author of pull-request in the end. Default is true
- **unreleased-only**            

    Generate log from unreleased closed issues only.
- **[no-]unreleased**            

    Add to log unreleased closed issues. Default is true
- **unreleased-label [label]**   

    Add to log unreleased closed issues. Default is true
- **[no-]compare-link**          

    Include compare link (Full Changelog) between older version and newer version. Default is true
- **include-labels**  

    x,y,z      Only issues with the specified labels will be included in the changelog. Default is 'bug,enhancement'
- **exclude-labels**  

    x,y,z      Issues with the specified labels will be always excluded from changelog. Default is 'duplicate,question,invalid,wontfix'
- **bug-labels**  

    x,y,z          Issues with the specified labels will be always added to "Fixed bugs" section. Default is 'bug,Bug'
- **enhancement-labels**  

    x,y,z  Issues with the specified labels will be always added to "Implemented enhancements" section. Default is 'enhancement,Enhancement'
- **between-tags**  

    x,y,z        Change log will be filled only between specified tags
- **exclude-tags**  

    x,y,z        Change log will be exclude specified tags
- **max-issues [NUMBER]**        

    Max number of issues to fetch from GitHub. Default is unlimited
- **github-site [URL]**          

    The Enterprise Github site on which your project is hosted.
    - `github_changelog_generator --github-site http(s)://[hostname]`
- **github-api [URL]**           

    The enterprise endpoint to use for your Github API.
    - `github_changelog_generator --github-api http(s)://[hostname]/api/v3`
- **simple-list**                

    Create simple list from issues and pull requests. Default is false.
- **future-release [RELEASE-VERSION]** 

    Put the unreleased changes in the specified release number.

    This will replace `Unreleased` section to specified  tag. Useful, when you want to generate change log **before** 

    tagging.
                                    
- **[no-]verbose**               

    Run verbosely. Default is true
- **version**                    

    Print version number
- **help**                       

    Displays Help 