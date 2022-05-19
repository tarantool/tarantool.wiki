In some cases CI jobs are failing because of flaky tests or some other issues. Instead of rerunning them manually, you can use [the script](https://pastebin.com/VgewnUh6).

In order for it to work, you have to provide your: 
1. GitHub personal access token with permission to interact with workflows
2. Repo owner (by default it is tarantool)
3. Branch name
4. Timestamp of CI start for your branch