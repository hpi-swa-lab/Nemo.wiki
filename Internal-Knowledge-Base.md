## Install Metacello
https://github.com/dalehenrich/metacello-work

https://github.com/babelsberg/babelsberg-s

## OCompletion konfigurieren
    ConfigurationOfOCompletion loadStable

## Metacello-GIT
    ((MCGitHubRepository location: 'github://timfel/metacello-git/repository')
  highestNumberedVersionForPackageNamed: 'Metacello-Git') load.

[https://github.com/JumpIntoSqueak](https://github.com/JumpIntoSqueak)

    Problem:
        Stillstand bei "Hardcore checkout ..."
    Lösung:
        mcz von Marcel installieren (OSProcess-mt.66.mcz im Drive)
        dann: OSProcess accessor restartChildWatcherProcess.

## OmniBrowser
    (ConfigurationOfOmniBrowser project version: #stable) load

## OSProcess konfigurieren
    ConfigurationOfOSProcess load	