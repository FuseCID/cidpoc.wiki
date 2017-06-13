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

### Build Dependencies

[this](https://blog.jetbrains.com/teamcity/2012/04/teamcity-build-dependencies-2)

### Automatic Merge

See [this](https://confluence.jetbrains.com/display/TCD10/Automatic+Merge).

### Build Chain

See [this](https://confluence.jetbrains.com/display/TCD10/Build+Chain)

### Tagging builds

See [this](https://confluence.jetbrains.com/display/TCD10/VCS+Labeling)
