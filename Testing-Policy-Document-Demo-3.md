## Testing Policy Document

### Introduction
The following document is the Testing Policy Document of Veritas Labs. It outlines the technologies, procedure and requirements followed when testing the system.

### Software/Technology for Testing:

#### PyTest
Pytest was chosen as the Backend testing framework for the following reasons:
+ PyTest integrates well with Python and FastAPI, which are used to develop the Backend of the project.
+ PyTest is relatively simple and easy to use.
+ PyTest-cov allows the team to measure coverage and work towards the 85% coverage non-functional requirement.

#### Jest
Jest was chosen as the Frontend testing framework for the following reasons:
+ The team is familiar with Jest.
+ Jest integrates well with JavaScript/TypeScript and React-based applications.
+ Jest provides support for mocking, assertions and automated unit testing.
+ Jest allows the Frontend components and logic to be tested independently.

#### Playwright
Playwright was chosen as the End-to-End testing framework for the following reasons:
+ Playwright supports automated testing of complete user workflows through the application.
+ Playwright can test interactions between the Frontend and Backend, making it suitable for validating system integration.
+ Playwright supports multiple browsers, allowing the application to be tested across different browser environments.
+ Playwright integrates well with GitHub Actions, allowing End-to-End tests to be executed automatically as part of the CI pipeline.

### Testing:
#### Unit Testing
Unit tests should be done with PyTest for the Frontend and Jest for the Backend. Furthermore, all unit tests must achieve an 85% coverage. The strategy of unit testing used by the system is White-Box Unit Testing.

##### Example of Backend Unit Testing
<img width="1421" height="600" alt="image" src="https://github.com/user-attachments/assets/7d21264d-918d-447d-89a2-a5e1101aeb54" />

##### Example of Frontend Unit Testing
<img width="1417" height="600" alt="image" src="https://github.com/user-attachments/assets/c41089b9-ef65-4489-ba0f-fc0a6aac48a2" />

#### Integration Testing
Each developer is responsible for the integration tests of their own code. The method for integration testing is Top-Down. The Backend has integration tests with the database, and the collection of Backend and database has integration tests with the storage. Finally, the collection integrates with the Frontend.

##### Example of Backend Integration Testing
<img width="1422" height="796" alt="image" src="https://github.com/user-attachments/assets/18dbed90-4bed-4a92-abe7-11cc238b0903" />

##### Example of Backend Intregration Testing
<img width="1411" height="837" alt="image" src="https://github.com/user-attachments/assets/3488bbf5-17d8-49cf-ae21-bf519ca1342b" />

#### End-to-End Testing
Playwright End-to-End Tests should be written for each use case and must pass before entering production.

##### Example of End-to-End Intregration Testing
<img width="1400" height="207" alt="image" src="https://github.com/user-attachments/assets/700b68d6-f52e-47ed-924f-50ecd2c3bffe" />

### Environments:
#### Development
There is a testing environment available to engineers only.

#### Production
The production is automatically deployed.
