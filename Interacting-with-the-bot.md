These are the available commands:

```
alive           - Returns a test reply to inform that the bot is alive
check           - Checks a post for plagiarism: check <answer url>
clear           - Tells the bot that everything is okay, after he warned that some executions failed
quota           - Returns the remaining api-quota
say             - Echoes the user input
status          - Returns statistics about the current status
update          - Checks if an update is available
commands        - Returns the list of commands associated with this bot
```


**Note about the "clear" command:**

This command won't fix any issues. It just resets the variable that prevents Guttenberg from asking for help multiple times in a row like this:

> Please help me! The last successful execution finished at 2017-02-01T00:00:00.088Z