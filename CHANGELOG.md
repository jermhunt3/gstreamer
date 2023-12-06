# Changelog


## 2023-02-24
- Clean up the commented-out code that was left from debugging

## 2023-03-08
- Correct the default so it matches what the documentation says

## 2023-03-17
- Add a smoke test that runs in CI to catch obvious regressions

## 2023-03-23
- Handle connection reset by the peer without crashing the worker

## 2023-03-26
- Improve the CLI help text so it's clear how to use each option

## 2023-03-29
- Add integration tests for the new export endpoint

## 2023-04-01
- Add integration test that covers the full flow from request to response

## 2023-04-04
- Add integration test that covers the full flow from request to response

## 2023-04-10
- Support environment-specific overrides via separate config files

## 2023-04-13
- Simplify error messages so they are actionable for the end user

## 2023-04-19
- Handle connection reset by the peer without crashing the worker

## 2023-04-28
- Correct the logic that determined whether to use cache or not

## 2023-05-01
- Clean up the deprecated alias and point callers to the new name

## 2023-05-25
- Fix issue where empty input was not validated before passing to the parser

## 2023-05-28
- Refactor config loading into a separate module for better testability

## 2023-06-06
- Improve performance by caching the result of the expensive lookup

## 2023-06-12
- Bump minimum Python version to 3.10 and update type hints accordingly

## 2023-06-27
- Simplify the auth flow by using a single token source

## 2023-06-30
- Bump the CI image to use the latest stable runner version

## 2023-06-30
- Refactor the main entry point to make it easier to test

## 2023-07-06
- Correct the formula used for calculating the backoff delay

## 2023-07-06
- Add integration tests for the new export endpoint

## 2023-07-09
- Handle missing optional field in the response without raising

## 2023-07-12
- Refactor the client to use async context manager for the session

## 2023-07-18
- Improve performance by caching the result of the expensive lookup

## 2023-07-18
- Bump version to 1.2.0 and add changelog entry for the new features

## 2023-07-18
- Simplify the dependency injection so it's easier to mock in tests

## 2023-07-18
- Adjust buffer size for the stream reader to reduce memory usage

## 2023-07-21
- Update the changelog with the fixes included in this release

## 2023-07-21
- Fix the encoding issue when reading config files with non-ASCII

## 2023-07-21
- Add integration test that covers the full flow from request to response

## 2023-07-21
- Add validation for the config schema before applying settings

## 2023-07-24
- Clean up the test fixtures and move shared data to a single file

## 2023-07-24
- Bump dependency to get the security fix for the reported CVE

## 2023-07-27
- Handle the partial write case and retry the remaining bytes

## 2023-07-30
- Simplify the dependency injection so it's easier to mock in tests

## 2023-08-08
- Implement proper cleanup of resources when the process receives SIGTERM

## 2023-08-08
- Clean up the deprecated alias and point callers to the new name

## 2023-08-23
- Fix the memory leak in the long-running worker process

## 2023-09-13
- Handle edge case when the response body is empty but status is 200

## 2023-09-13
- Clean up debug print statements before the release

## 2023-09-19
- Handle the partial write case and retry the remaining bytes

## 2023-09-19
- Handle missing optional field in the response without raising

## 2023-09-22
- Fix the test that was flaky due to reliance on system time

## 2023-10-04
- Remove the feature flag now that the feature is fully rolled out

## 2023-10-04
- Handle connection reset by the peer without crashing the worker

## 2023-10-10
- Support passing options through the config file as well as CLI

## 2023-10-13
- Handle connection reset by the peer without crashing the worker

## 2023-10-16
- Refactor config loading into a separate module for better testability

## 2023-12-06
- Update dependencies and resolve compatibility warning from pytest
