Here is a list of open-source alternative changelog-generation projects. And quick review of this abilities:

1. [github-changelog-generator](https://github.com/piwik/github-changelog-generator) - simple list of closed issues
    - [example](https://github.com/piwik/github-changelog-generator/blob/master/screenshot.png)
2. [github-changelog](https://github.com/tschaub/github-changelog) - generator based on JS
    - without any links and separation lists 
    - [example](https://github.com/tschaub/github-changelog/blob/master/changelog.md)


4. [git-release-notes](https://github.com/ariatemplates/git-release-notes) - another JS generator
    - no examples provided

3. [GitReleaseNotes](https://github.com/JakeGinnivan/GitReleaseNotes)
    - written on C# - only for Windows!
    - without oath token (you can't make more that 50 requests to server)
    - lack of configurations
    - [example](https://github.com/JakeGinnivan/GitReleaseNotes/blob/master/ReleaseNotes.md)

4. [GitHubReleaseNotes](https://github.com/Particular/GitHubReleaseNotes) - another generator on C#
    - Windows only
    - mandatory strict rules for naming tags and milestones
    - lack of configurations

4. [generator-release](https://github.com/walmartlabs/generator-release) - looks very similar to mine, but:
    - without oath token (you can't make more that 50 requests to server)
    - no label-filtering, separate lists of different issues.
    - lack of customisation abilities
    - buggy, missed some issues
    - [example](https://github.com/walmartlabs/generator-release/blob/master/release-notes.md)

1. [github-changes](https://github.com/lalitkapoor/github-changes) - most popular alternative (according github stars)
    - no issues support, only pull requests
    - no label-filtering, separate lists of different issues.
    - [example](https://github.com/lalitkapoor/github-changes/blob/master/CHANGELOG.md)

2. [ajoslin/conventional-changelog](https://github.com/ajoslin/conventional-changelog)

5. [VCLog](https://rubyworks.github.io/vclog)
    - customizable via DSL
    - probably first to support labels, but uses old format `[foo]` (this was before `:foo:` notation became popular).
    - supports commit prioritization
    - cross-VCS, works with mercurial too
    - can output CHANGELOG or HISTORY style
    - a bit out of date, but plans to update soon

*If you know other projects - feel free to edit this Wiki page!*