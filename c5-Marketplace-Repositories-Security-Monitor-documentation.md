The **GitHub Repository Monitor** provides a comprehensive overview of the build and test status for Axonivy connectors. It keeps developers informed of any build or test failures and ensures timely awareness. The data is refreshed automatically every hour.

You can access the page using the following link: https://market.axonivy.com/monitoring

<img width="755" height="724" alt="image" src="https://github.com/user-attachments/assets/392001c4-8186-4ea4-9a98-eb9e7be0bfda" />

# What is being monitored
* The status of the DEV and CI builds
* The status of unit tests
* **Focused Market Extensions:** receive daily attention based on the market monitor.
* **Standard Market Extensions:** maintained on demand or upon request.

# Differences between the builds
* **DEV Build:** Validates whether the connector is compatible with the latest Ivy API (nightly build).
* **CI Build:** Uses a fixed Ivy version to verify that the connector works with the official release.
> # Details of Each Build
> * You can click on the badge of either CI-Build or DEV-Build to view the corresponding test results.
> <img width="398" height="445" alt="image" src="https://github.com/user-attachments/assets/27dff5d8-455f-4288-8845-57b78aa14c70" />

# Details of Each Build
* You can click on the badge of either CI-Build or DEV-Build to view the corresponding test results.
<img width="398" height="445" alt="image" src="https://github.com/user-attachments/assets/27dff5d8-455f-4288-8845-57b78aa14c70" />

# Numbers meaning
* **Passed:** total number of successful tests.
* **Failed:** total number of failed tests.
* **Mock:** number of mock tests, split in 2 columns: passed (✅) and failed (❌)
* **Real:** number of real tests, split in 2 columns: passed (✅) and failed (❌)
<img width="399" height="445" alt="image" src="https://github.com/user-attachments/assets/69506206-2ae7-485f-b35a-ce5adcaef38e" />

# Test results
* Results of the Java API tests of selected connector's workflows. These include unit tests as well as Selenium-based tests that validate UI interactions within processes.
* **Mock Tests:** Use predefined mock responses for all test scenarios.
* **Real Tests:** Make actual calls to third-party APIs using real credentials, receiving real response objects. These tests are to check if the third-party APIs are still available or not.
<img width="756" height="663" alt="image" src="https://github.com/user-attachments/assets/f4d16f1a-c28f-4b40-a2c9-fc47157ac486" />
