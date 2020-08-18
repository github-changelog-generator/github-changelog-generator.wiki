### Here is a list of alternatives (but none satisfied my requirements) with quick review of pros and cons of them.

1. [**github-changelog-generator (this repo)**](https://github.com/piwik/github-changelog-generator) - simple list of closed issues
    - ✅ cross-platform (Windows, OSX, Linux)
    - ✅ Support for both issues & pull requests
    - ✅ Docker support
    - ✅ Oauth token support
    - ✅ Customizable (flexible filters and settings)
    - ✅ Supports GitHub / GitLab, TFS, BitBucket
    - Written in ruby
    - [example](https://github.com/piwik/github-changelog-generator/blob/master/screenshot.png)
2. [github-changelog](https://github.com/tschaub/github-changelog) - generator based on JS
    - ❌ without any links and separation lists
    - [example](https://github.com/tschaub/github-changelog/blob/master/changelog.md)


4. [git-release-notes](https://github.com/ariatemplates/git-release-notes) - another JS generator
    - ❌no examples provided

3. [GitReleaseNotes](https://github.com/JakeGinnivan/GitReleaseNotes)
    - ❌ only for Windows (written on C#)!
    - ❌ without oath token (you can't make more that 50 requests to server)
    - ❌ lack of configurations
    - [example](https://github.com/JakeGinnivan/GitReleaseNotes/blob/master/ReleaseNotes.md)

4. [GitHubReleaseNotes](https://github.com/Particular/GitHubReleaseNotes) - another generator on C#
    - ❌ Windows only
    - ❌ mandatory strict rules for naming tags and milestones
    - ❌ lack of configurations

4. [generator-release](https://github.com/walmartlabs/generator-release) - looks very similar to mine, but:
    - ❌ without oath token (you can't make more that 50 requests to server)
    - ❌ no label-filtering, separate lists of different issues.
    - ❌lack of customisation abilities
    - ❌ buggy, missed some issues
    - [example](https://github.com/walmartlabs/generator-release/blob/master/release-notes.md)

1. [github-changes](https://github.com/lalitkapoor/github-changes)
    - ❌ no issues support, only pull requests
    - ❌ no label-filtering, separate lists of different issues.
    - [example](https://github.com/lalitkapoor/github-changes/blob/master/CHANGELOG.md)

2. [conventional-changelog](https://github.com/conventional-changelog/conventional-changelog-cli)
    - [example](https://github.com/ajoslin/conventional-changelog/blob/master/CHANGELOG.md)

3. [conventional-github-releaser](https://github.com/conventional-changelog/conventional-github-releaser)
    - [example](https://github.com/stevemao/conventional-github-releaser/releases)

5. [VCLog](https://rubyworks.github.io/vclog)
    - ❌ a bit out of date, but plans to update soon
    - ❌ example?

6. [ins0/github-changelog-generator](https://github.com/ins0/github-changelog-generator)
    - as author says in readme:

        > inspired by https://github.com/skywinder/github-changelog-generator implemented in PHP.

    - looks very similar, but don't know anything about functionality
    - [example](https://github.com/ins0/github-changelog-generator/blob/master/CHANGELOG.md)

7. [rvagg/changelog-maker](https://github.com/rvagg/changelog-maker)
    - ❌ commit-based change log generator
    - [example](https://github.com/iojs/io.js/blob/v1.x/CHANGELOG.md#commits)

8. [zephiransas/octocam](https://github.com/zephiransas/octocam)
    - ❌ pull request only.
    - ✅ Generate CHANGELOG from range of merge date.

9. [thejefe/gplan](https://github.com/TheJefe/gplan)
    - ✅integrates with or without [Planbox](https://www.planbox.com/)
    - [example](https://cloud.githubusercontent.com/assets/2390653/7863992/7dd34df2-052d-11e5-80ef-77c2cef5b658.png)

10. [tf/pr_log](https://github.com/tf/pr_log)
     - ✅intended for handwritten changelogs
     - ❌pull requests only
     - ✅uses GitHub milestones

11. [jasminsehic/pullrequestreleasenotes](https://github.com/jasminsehic/pullrequestreleasenotes)
     - Generates semantic release notes in markdown from merged commit pull request title and its labels
     - ✅Supports GitHub, GitLab, TFS, BitBucket
     - Can optionally publish markdown to Atlassian Confluence and Slack

12. [duraki/devist](https://github.com/duraki/devist)
     - specifically crafted (raw) readable format (what is it? links?)
     - out-of-the-box git & deployment integration
     - ruby gem/cli
     - [example](http://devist.io/img/convert.png)

13. [fossamagna/github-changelog-generator](https://github.com/fossamagna/github-changelog-generator)
     - Written in Javascript
     - Can be used with `.ejs` templates
     - No examples provided

14. [dvmonroe/release-notes](https://github.com/dvmonroe/release-notes)
     - Written in ruby
     - Similar, but based on your git log/commit subject lines rather than GH api

15. [git-chglog/git-chglog](https://github.com/git-chglog/git-chglog)
     - Written in Golang
     - Commit message and format
     - Changelog templates

16. [cswebworks/CS.Changelog](https://github.com/cswebworks/CS.Changelog)
     - Written in C#/.Net standard/Core making it available on Windows, Unix and Mac
     - ✅ Gitflow-conventions based, independent of GH API (or any server)
     - Output to Json, Xml, Markdown and Html
     - Supports append, changes to modified change log are persisted
     - Supports human friendly release names, configurable change categories.
     - Configurable commit /issue tracker details linking
     - ❌ Quite alpha
     - [example](https://github.com/cswebworks/CS.Changelog/raw/develop/Changelog_Example.png)

17. [nextreleaseio/next-release](https://github.com/nextreleaseio/next-release)
     - ✅ GitHub App based integration
     - ✅ Support for both issues & pull requests
     - Generates semantic release notes in markdown based on merged pull request / issue titles and their labels
     - ✅ Slack notification support
     - ✅ Optional export to MS Word
     - Past Release Note filtering & searching
     - [example](https://github.com/nextreleaseio/example-branch-per-environment/pull/5)

 <!--- For the convenience of future contributors, Please, do not remove the last line from the wiki! -->
1. [**_Add your project here (click me!)_**](https://github.com/skywinder/Github-Changelog-Generator/wiki/Projects-using-Github-Changelog-Generator/_edit)

*If you know other projects - feel free to edit this Wiki page!*
