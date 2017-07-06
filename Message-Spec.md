

## Notes on identifiers in messages

It is expected initially that there will only be one client (chorusClientId) active per web socket connection
However, chorusClientId is generally sent with each message, to facilitate the multiplexing of messages from more than
one client over the same connection, if this becomes necessary

### CONNECT

A Chorus client should send this message first once a web socket connection has been established to the server.
This message must be sent before PUBLISH_STEP

    {
      "type" : "CONNECT"
      "chorusClientId" : "fusionWidgetTestClient"                               # Unique ID representing the client component which must be consistent throughout session
      "description" : "A mock browser client to test Fusion widget library"     # Description of the client component
    }

### PUBLISH_STEP

The Chorus client sends this message to provide details of a Step which the interpreter can ask to execute..
In general all steps are sent on establishing a web socket connection to the StepServer, followed by a 'STEPS_ALIGNED'.
However, it's also possible to publish a new step dynamically even after STEPS_ALIGNED has been sent

    {
      "type" : "PUBLISH_STEP"
      "chorusClientId" : "fusionWidgetTestClient"                    # Unique ID representing the client component
      "stepId" : "123e4567-e89b-12d3-a456-426655440000"              # A uuid which uniquely identifies the step
      "pattern" : "I type (.*) into the (.*) text field"             # a regular expression to match against step text in the feature files, may contain capture groups
      "pendingMessage" : "This step is pending implementation"       # Optional, set this text to indicate a step is 'pending' and the interpreter will skip any scenario which uses it
      "technicalDescription" : "exported by the class LoginDialog"   # May contain technical details which help to identify and describe the step to a developer, e.g. this may include implementing Class name,  line number if appropriate and available
      "retryDuration" : 2000                                         # Duration in milliseconds for which Chorus Interpreter will retry a failing step, 0 to turn off retry
      "retryInterval" : 100                                          # Interval in milliseconds at which Chorus will poll a failing step during the retry period
    }

### STEPS_ALIGNED

Once all steps have been published, the Chorus client should send this message.
This message signals to the interpreter that the Chorus client is ready for testing to begin.

    {
        "type" : "STEPS_ALIGNED"
        "chorusClientId" : "fusionWidgetTestClient"               # Unique ID representing the client component
    }


### EXECUTE_STEP

The Chorus interpreter/Step Server will send a Chorus client this message to ask for a step to be invoked.
Note, arguments are generated my matching the capture groups in the pattern against the step text in the feature file.
These will be sent as Strings - if required the client library should do type coercion into required types

    {
      "type" : "EXECUTE_STEP",
      "chorusClientId" : "fusionWidgetTestClient"                  # Unique ID representing the client component
      "stepId" : "123e4567-e89b-12d3-a456-426655440000",           # UUID of the step to execute
      "executionID" : "2001251-1034",                              # A String identifier uniquely identifying this step execution
      "pattern" : "I type (.*) into the (.*) text field",          # Pattern associated with the step being executed
      "arguments" : [ "janick", "username" ],                      # Arguments, a List of String, one value per capture group in the pattern
      "timeoutPeriodSeconds" : 60,                                        # Number of seconds after which the interpreter will time out the step execution and fail the step, the client must respond within this timeframe
      "contextVariables" : {                                      # A map of Chorus Context variables conveying test state, initially supporting only fields of type Number, String or Boolean
        "loginId" : "Nick E",                                     # these variables are passed to the step implementation and may be referred to during the step execution
      }
    }


### STEP_SUCCEEDED

The Chorus client will send a this message back to the interpeter to signal the successful execution of a Step.
The contextVariables are sent back unchanged, unless the step implementation explicitly modifies or clears them

    {
      "type" : "STEP_SUCCEEDED",
      "chorusClientId" : "fusionWidgetTestClient"                    # Unique ID representing the client component
      "stepId" : "123e4567-e89b-12d3-a456-426655440000",             # UUID of the step to executed
      "executionId" : "2001251-1034",
      "result" : "janick",                                           # Optional field, result is a short String representing a result of invoking the step which is shown in the interpreter output/test results
      "contextVariables" : {
        "loginId" : "Nick E",
      }
    }

### STEP_FAILED

The Chorus client will send a this message back to the interpreter to signal a failure while executing a Step.
This is used when an assertion fails (a condition being testing is false ) or when a technical problem or error condition prevents successful execution

    {
      "type" : "STEP_FAILED",
      "chorusClientId" : "fusionWidgetTestClient"                    # Unique ID representing the client component
      "stepId" : "123e4567-e89b-12d3-a456-426655440000",             # UUID of the step to executed
      "executionId" : "2001251-1034",
      "description" : "No such text field exists",
      "errorText" : ""                                               # Optional, in the case of an error condition preventing step success may be a stack trace or line number indication error location
    }

