---
summary: Monitor and analyze timer logs in OutSystems Developer Cloud (ODC) through the ODC Portal to track execution times and troubleshoot issues effectively.
tags:
  - Logging
  - Monitoring
  - Timers
  - Troubleshooting
locale: en-us
guid: 95C30236-ADCA-464E-AD86-A3437E9F3FEF
app_type: mobile apps, reactive web apps
platform-version: odc
figma:
audience:
  - Developer
  - Platform administrator
outsystems-tools:
  - odc portal
coverage-type:
  - apply
  - unblock
topic:
  - monitor-timer-execution
isautopublish: true
---

# Monitor Timers

OutSystems logs enable you to display information for a stage, an app, or all apps. You monitor Timers manually in ODC Portal. Mentor Studio doesn't change Timer logs. After you validate a Timer that Mentor Studio creates, use the logs to confirm that the Timer runs. For the validation checks, refer to [Validate the Timer](timer-create-run.md#validate-the-timer).

Timer logs display the following:

* The last time a timer executed
* How long the action took to complete

You can sort the log list by severity and display any combination of errors, warnings, and informational messages.  

To view the logs go to the ODC (OutSystems Developer Cloud) Portal and then from the left Nav panel select **Monitor** > **Logs**.

Logs also provide detail information for each message. To access the detail information for a message, click on the **message time**. The detail page opens, and you can see:

* The name of the message and the date and time it occurred
* The severity level, the app, and the user (if applicable)
* The error message
* Stack information
  
Toward the bottom of the page there is a list of related logs and activities. You can use this information to continue to research the root cause of the problem.

To better understand how Timers work  in OutSystems, see [Use Timers](intro.md).

## Timer log entries

To confirm that a Timer ran, check how long a run took, or find out why a run failed, filter the logs by the Timer name. Depending on how a run ends, the Timer writes the following entries to the app logs:

| Severity | Message | When the entry appears |
| -------- | ------- | ---------------------- |
| **Information** | `Timer TIMER_NAME: finished successfully in DURATION milliseconds` | The Timer action completed without an error. |
| **Information** | `Timer TIMER_NAME: finished with error in DURATION milliseconds` | The Timer action ended with an unhandled exception, for example because the run reached its timeout. |
| **Error** | `Timer TIMER_NAME: execution error (inside action 'ACTION_NAME')` | The Timer action ended with an unhandled exception. The Timer writes this entry before the **finished with error** entry. The detail page of the entry shows the error message and the stack. |

The messages use the following placeholders:

* `TIMER_NAME`: The name of the Timer.
* `DURATION`: The duration of the run, in milliseconds.
* `ACTION_NAME`: The name of the action that the Timer runs.

To find out why a run failed, filter the logs by the **Error** severity and open the entry for the Timer. To check the duration of each run, filter by the **Information** severity.
