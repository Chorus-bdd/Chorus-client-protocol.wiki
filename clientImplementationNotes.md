
### Concurrency of step invocations

In general it's expected that only one Chorus interpreter will execute steps on a connected client at a time, and that steps will be executed sequentially
If the interpreter sends an 'EXECUTE_STEP' message while a step is already executing, a STEP_FAILURE should be sent with a description which includes
'A step is already executing ' and the executionId of the step in progress

### Timeouts

The Chorus interpreter sends a timeout period in seconds along with the EXECUTE_STEP message
If no response is received in this time, the interpreter will fail the step, fail the scenario, and move on
DISCUSS - should there be an extra message send from the interpter to the client to ask the Chorus client to abort in this case?

### Handling latencies

Since this is distributed testing, some steps which check or assert pass/fail conditions may need to be allowed some time to evaluate

For example, if there are two connected UI clients under test, and a button click in one UI sends a message which leads to an extra row in grid in another,
then we may need to allow some time for that message to be send and arrive, and the grid to be populated.

In Java, steps can be annotated with @PassesWithin to allow some time for a condition to pass, e.g:

    @PassesWithin(length=5)
    @Step("there are (\d+) rows in the grid")
    public void checkRowsInGrid(int rowCount) {
          assertEquals(rowCount, grid.getRowCount());
    }

When executing this step, Chorus will run the assertion periodically (every 100ms, configurable) for 5 seconds until the first time it passes.
Only if 5 seconds elapses within the assertion passing, then the step is considered to have failed

Each Chorus client implementation will likely need a similar mechanism for steps which assert conditions.

A similar concept is
@PassesThroughout(length=2)
This can be used to check that a condition is true initially, and continues to be true for a a period of time


