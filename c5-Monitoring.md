![Axon Ivy Banner - Mountain in Summer](https://github.com/axonivy-market/market/blob/master/.github/mountain_banner_summer.png)  

The **GitHub Repository Monitor** provides a detailed and transparent overview of the health and quality of all available market extensions. It summarizes the results of automated build pipelines, end-to-end tests, and unit test executions. The monitoring system runs automatically in the background and refreshes its data every hour, ensuring that the information displayed is always up to date.

This page can be accessed at https://market.axonivy.com/monitoring

![monitor-page](img/monitor-page.png)

# What is being monitored
* The status of the DEV / CI / E2E builds
* The status of unit tests
* **Focused Market Extensions** are those received daily attention. These connectors are considered high priority and are actively monitored every day to quickly detect and resolve any issues
* **Standard Market Extensions** are maintained on demand or upon request

# Differences between the builds
* **DEV Build:** Validates whether the connector is compatible with the latest Ivy API (nightly build).
* **CI Build:** Uses a fixed Ivy version to verify that the connector works with the official release.
* **E2E Build:** Validates our code works with the real API and confirms the endpoint is active and correct.

# Modes of the monitor
The monitor can be viewed in two different modes:

## Default Mode
When clicking on one of these build status badges (Passing/Failing), they are redirected to the corresponding GitHub Actions build run. This makes it easy to view the raw build logs and outputs, which is particularly useful when investigating build failures. For example, clicking the badge for the a-trust-connector takes you to this [build action run](https://github.com/axonivy-market/a-trust-connector/actions/runs/17779431729).

## Report Mode
Report mode provides a more detailed breakdown. It reveals the exact number of tests that were executed and whether each test succeeded or failed.

By clicking on a badge in this mode, users are taken to a comprehensive test report that shows precisely which test methods have failed and which have passed. 

This level of detail is extremely helpful for developers, as it allows them to pinpoint the root cause of an issue and decide whether it stems from a specific method, a workflow, or an external dependency.

### Test results
Results of the Java API tests of selected connector's workflows. These include unit tests as well as Selenium-based tests that validate UI interactions within processes.

![test-result](img/test-result.png)

# Interactive features

## Sorting
By clicking on the column headers, users can reorder the table entries. For example, you can sort repositories alphabetically by name, by build result or reorder them so that failing builds appear at the top of the list. This makes it easy to prioritize which requires attention. By default, the table is sorted by market extension name.

![sort-build](img/sort-build.png)

## Seaching
A search bar is available above the table, allowing users to filter extensions by keyword. This is particularly useful when working with dozens of extensions, since typing part of a product name will instantly narrow down the list to only relevant results.

![search-bar](img/search-bar.png)

## Pagination
The table supports pagination to manage large sets of extensions. Users can decide the number of items displayed per page and quickly navigate between pages:
* 10 items per page – ideal for compact viewing or smaller screens.
* 20 items per page – balances readability with fewer page switches.
* All – shows the full list of connectors on a single page, which is convenient for scanning the complete set at once.

![pagination](img/pagination.png)