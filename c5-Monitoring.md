![Axon Ivy Banner - Mountain in Summer](https://github.com/axonivy-market/market/blob/master/.github/mountain_banner_summer.png)  

The **GitHub Repository Monitor** provides a comprehensive overview of the build and test status for Axonivy connectors. It keeps developers informed of any build or test failures and ensures timely awareness. The data is refreshed automatically every hour.

You can access the page using the following link: https://market.axonivy.com/monitoring

<img width="976" height="716" alt="image" src="https://github.com/user-attachments/assets/185b855c-e693-4dd1-882b-39e41314c260" />

# What is being monitored
* The status of the DEV / CI / E2E builds
* The status of unit tests
* **Focused Market Extensions:** receive daily attention based on the market monitor.
* **Standard Market Extensions:** maintained on demand or upon request.

# Differences between the builds
* **DEV Build:** Validates whether the connector is compatible with the latest Ivy API (nightly build).
* **CI Build:** Uses a fixed Ivy version to verify that the connector works with the official release.
* **E2E Build:** Validates our code works with the real API and confirms the endpoint is active and correct.
## Details of Each Build
* You can click on the badge of either CI-Build/ DEV-Build/ E2E-Build to view the corresponding test results.
<img width="459" height="310" alt="image" src="https://github.com/user-attachments/assets/8a24099e-3ead-424c-b728-6535d6214dad" />

# Numbers meaning
* **Passed:** total number of successful tests.
* **Failed:** total number of failed tests.
<img width="462" height="306" alt="image" src="https://github.com/user-attachments/assets/c3c822bf-7a98-4f0f-8e97-85cdc5fb2880" />

# Test results
* Results of the Java API tests of selected connector's workflows. These include unit tests as well as Selenium-based tests that validate UI interactions within processes.
<img width="998" height="837" alt="image" src="https://github.com/user-attachments/assets/b2aaa2ee-ac64-4e65-98ac-78bb7512972b" />