# Test Data

This repository provides synthetic test data for the various applications of the [Swiss Post e-voting system](https://gitlab.com/swisspost-evoting/e-voting/e-voting). It includes XML files, JSON files, and other resources used for testing
and validation.

## Security Considerations

All data in this repository is synthetic and intended solely for testing purposes. It does not contain any real or production data.

Please note that, in a production environment, data may be additionally protected through encryption and digital signatures. For the sake of simplicity, such protections are omitted or simplified in this test data.

## Structure

The testdata repository contains the following:

| Folder                     | Content                                                                                                                                                                                                                                        |
|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| direct-trust               | Contains direct trust keystores used to perform end-to-end tests. Direct trust keystores ensure the authenticity and integrity of protocol messages, as described in the "Channel Security" section of the system specification.               |
| election-events            | Provides input data for executing end-to-end election event tests. Includes all relevant file interfaces that may be produced or consumed by various components or downstream systems, including the verifier of the Swiss Post Voting System. |
| protocol-algorithms        | Contains test vectors for validating the algorithms defined in the system and verifier specifications. Supports the independent implementation of verifier software for the Swiss Post Voting System.                                          |
| voter-portal-configuration | Contains a test configuration of the voter portal (Logo, text blocks, favicon) that is necessary to run a local instance of the voter portal.                                                                                                  |                                                                                   

## Usage

This repository is used by various applications during their build process to validate functionality and ensure compatibility. Additionally, users can manually use the test data to perform end-to-end tests or to test individual components of the e-voting system in isolation.

## Additional Documentation

| Name                   | Link                                                                                           |
| ---------------------- | ---------------------------------------------------------------------------------------------- |
| System Specification   | [System Specification](https://gitlab.com/swisspost-evoting/e-voting/e-voting-documentation/-/blob/master/System/System_Specification.pdf?ref_type=heads)     |
| Verifier Specification | [Verifier Specification](https://gitlab.com/swisspost-evoting/e-voting/e-voting-documentation/-/blob/master/System/Verifier_Specification.pdf?ref_type=heads) |
| Architecture Document  | [Architecture Document](https://gitlab.com/swisspost-evoting/e-voting/e-voting-documentation/-/blob/master/System/SwissPost_Voting_System_architecture_document.pdf?ref_type=heads)   |
| evoting-e2e-dev        | [evoting-e2e-dev](https://gitlab.com/swisspost-evoting/e-voting/evoting-e2e-dev)               |

## Changelog
An overview of all major changes within the published releases is available [here.](CHANGELOG.md)
