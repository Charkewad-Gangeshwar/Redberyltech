# Support Ticket QA Assessment

- `docs/C01_test_cases.md`: manual test cases
- `docs/C02_defect_report.md`: defect report and lifecycle
- `src/test/java/CreateTicketTest.java`: Selenium + TestNG automation
- `app/index.html`: demo page built from R1-R7 (the real application was not provided)

## Run
Needs JDK 11+, Maven, Chrome.

    mvn test
    mvn test -Dheadless=true

The demo page simulates the server in the browser. To test a real app, change `appUrl` and the locators.
