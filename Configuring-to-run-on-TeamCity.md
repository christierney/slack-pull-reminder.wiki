## Configuration

When working in an environment with TeamCity, a convenient way to run this script on a regular schedule would be to use a TeamCity builder.

The script uses Python 3: if that is available for a TC agent then it can be used directly. If it is not available but Docker is provided, then the standard Python Docker image can be used to run the script (this will be the approach covered here).

1. Configure a new TC Build
2. Attach this repository as a VCS Root
3. Add a command line build step with a command such as:
```
docker run --rm --name my-running-script -v "$PWD":/usr/src/myapp -w /usr/src/myapp python:3 python reminder.py \
 -k '%Webhook%' \
 -d '%GitHub%' \
 -u '%Username%' \
 -p '%Password%' \
 %Repositories%
```
The above makes extensive use of TC parameters so the build easily be re-used. Those parameters should be specified on the
appropriate page. An explanation of the command line is that it creates an ephemeral docker container named `my-running-script` which bind mounts the current directory into `/usr/src/myapp` which it then treats as the working directory and invokes python with the provided arguments.

4. Schedule the build
Add a new Trigger -> Schedule Trigger with an appropriate rate or cron expression.

An example cron expression for reminders during work hours is:
```
Date/Time: Cron command: 0 0 08-18 * * 1-5 * (Server Time Zone - EST America/New York)
```

## Populating the List of Repositories

To generate a list of repositories in a format suitable for specifying a parameter, `curl` and `jq` can be used to query the GitHub API. For example to retrieve all repositories within a given organization this command can be used:

```
curl -u "myUserName" https://www.github.com/api/v3/orgs/myOrg/repos | jq -r ".[].full_name | \"'\(.)' \\\\\""
```