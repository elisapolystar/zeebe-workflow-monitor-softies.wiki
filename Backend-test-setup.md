## Overview

The backend test setup can be used to test dataflow through the backend. The setup includes test suites for both funtional and load testing with BPMN processes and instances.

The test setup connects to the backend's websocket as a client, feeds data to the backend using `zbctl` and verifies that the correct data is accessible from the websocket.

![integration-test-setup](https://github.com/elisapolystar/zeebe-workflow-monitor-softies/assets/98332923/47fa7423-5f47-42f6-9ffb-69cd52dbdd00)

The test setup is written with Robot Framework and uses a Python virtual environment for running.

## Running the tests

The recommended way of running the tests is to use the manually triggerable GitHub Action from this repository. It will start the SUT, run the tests and archive the robot logs.

For instructions on how to run the tests **locally**, see [testing readme](../tree/main/src/test/integration_test).

## Configuring the tests

The test setup allows small configuration changes by changing the [variable files](../tree/main/src/test/integration_test/variables). These include configuring the test data that is used with `bpmn.yml` and changing basic websocket requests and responses with `websocket_messages.yml`.
