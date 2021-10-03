Because Yasai is a largely visual project, there is very little unit testing capability. Instead, distinct features of the framework are tested in isolated environments known as *test scenarios*. These test scenarios serve as separate screens where individual features can be implemented and tested against. A good test scenario is one which tests a small portion of the framework and provides visual cues (such as text) to clearly indicate whether everything is working as expected.

To create a new test scenario, make a new class under `Yasai.Scenarios` named `<Thing you want to test>Test`. As the testing interface uses reflection to scan the entire test namespace however, placing the test scenario in a different namespace entirely is possible.

In the newly created class place the `[TestScenario]` attribute on the class. If you are using an IDE like rider, it will probably tell you the class is unused, you can ignore this message. Finally, ensure the class inherits `Scenario`. Altogether the class should look like the following:

```cs
namespace Yasai.Tests.Scenarios
{
    [TestScenario]
    public class MySingleYasaiTest : Scenario
    {
        // test code
    }
}
```

As `Scenario`s are just `Screen`s, all the same construction rules apply.

Finally, you can run the testing interface, using left control to open the test picker, your scenario should already be added. Reopening the testing interface brings you back to the scenario which was opened last.

Please also keep in mind that the current testing setup is very temporary and is bound to change in future to accommodate better testing practices.