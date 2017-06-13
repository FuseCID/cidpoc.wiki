### GitHub Webhooks

[Installing GitHub Webhooks from TeamCity](https://blog.jetbrains.com/teamcity/2016/09/installing-github-webhooks-from-teamcity)

    wget https://teamcity.jetbrains.com/guestAuth/repository/download/TeamCityPluginsByJetBrains_TeamcityCommitHooks_Build/.lastPinned/teamcity-commit-hooks.zip
    sudo cp teamcity-commit-hooks.zip /usr//local/java/TeamCity/.BuildServer/plugins
    sudo systemctl restart teamcity

### Building Pull Requests

[Automatically Building Pull Requests from GitHub](https://blog.jetbrains.com/teamcity/2013/02/automatically-building-pull-requests-from-github-with-teamcity)

    wget http://teamcity.jetbrains.com/guestAuth/repository/download/bt398/lastest.lastSuccessful/teamcity.github.zip
    sudo cp teamcity.github.zip /usr//local/java/TeamCity/.BuildServer/plugins
    sudo systemctl restart teamcity

### Automatic Merge

Branch specification

    +:refs/(pull/*)/head

Build Feature, Automatic Merge, Watch builds in branches:

    +:pull/*
