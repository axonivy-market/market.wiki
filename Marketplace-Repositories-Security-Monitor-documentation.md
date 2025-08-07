
<img width="1259" height="727" alt="image" src="https://github.com/user-attachments/assets/d0b2291b-8521-4680-be72-c5d054c36133" />

# What is being monitored
* The status of the DEV and CI builds
* The status of unit tests

# Details of Each Build
* You can click on the badge of either CI-Build or DEV-Build to view the corresponding test results.
<img width="398" height="445" alt="image" src="https://github.com/user-attachments/assets/27dff5d8-455f-4288-8845-57b78aa14c70" />

# Differences between the builds
* **DEV Build:** Validates whether the connector is compatible with the latest Ivy API (nightly build).
* **CI Build:** Uses a fixed Ivy version to verify that the connector works with the official release.

# Test results
* Results of the Java API tests. These include unit tests as well as Selenium-based tests that validate UI interactions within processes.
<img width="1263" height="623" alt="image" src="https://github.com/user-attachments/assets/5471a125-95d7-4895-8556-2da775874b04" />


# Differences between mock and real tests
* **Mock Tests:** Use predefined mock responses for all test scenarios.
* **Real Tests:** Make actual calls to third-party APIs using real credentials, receiving real response objects.

# Numbers meaning
* **Passed:** total number of successful tests.
* **Failed:** total number of failed tests.
* **Mock:** number of mock tests, split in 2 columns: passed (✅) and failed (❌)
* **Real:** number of real tests, split in 2 columns: passed (✅) and failed (❌)
<img width="399" height="445" alt="image" src="https://github.com/user-attachments/assets/69506206-2ae7-485f-b35a-ce5adcaef38e" />
