## Sprint Elaboration

* [Sprint 1 Elaboration](https://github.com/Developer-DUCS/BlockchainSim/wiki/Sprint-1-Elaboration)
 * [Requirements](#Requirements)
   * [Backlog](#Backlog)
   * [User Case Model](#User-Case-Model)
   * [Actor Details](#Actor-Details)
 * [Requirements Analysis](#Requirement-Analysis)
   * [Create Account](#Create-Account-Analysis)
     * [Object Analysis](#Object-Analysis-Create-Account)
 * [Design](#Design)
   * [Elaboration Class Diagram](#Elaboration-Class-Diagram)
   * [Elaboration Architecture](#Elaboration-Architecture)
 * [Acceptance Plan](#Acceptance-Plan)
   * [Functionality Test](#Functionality-Test)
   * [Testing Methodology](#Testing-Methodology)

## Requirements

### Backlog
| Label | User Story |
| ----- | ----- |
| Make an Account | As a Creator I want to be able to create an account so I can interact with the app with the settings I choose. |  
| Login | As a Creator I want to be able to login so I can save block chain data that I have made. |  
| View a visualization | As a User I want to be able to visualize the blockchain simulation to allow for the concept to be better understood. |

### Use Case Diagram
![Sprint 1 Use Case Diagram](https://github.com/Developer-DUCS/BlockchainSim/blob/main/images/BtB_UseCaseDgm_Sp1.jpg)

### Actor Details
| Actor | Description |
| ----- | ----- |
| Creator | A Creator is anyone who makes an account in order to create their own blockchain simulations. |

## Requirements Analysis

For Sprint 1, we will begin by allowing users to register and log into their account.

#### Object Analysis

![Sprint 1 Object Analysis](https://github.com/Developer-DUCS/BlockchainSim/blob/main/images/sprint1%20object%20analysis.png)

## Design

### Elaboration Class Diagram

![Sprint 1 Elaboration Class Diagram](https://github.com/Developer-DUCS/BlockchainSim/blob/main/images/BtB_ElaborationClassDgm.jpg)

### Elaboration Architecture

![Sprint 1 Architecture](https://github.com/Developer-DUCS/BlockchainSim/blob/main/images/elaborationArchitecture.jpg)

## Acceptance Plan

### Functionality Test
*Creating an account*

By the end of sprint 1 the following will be implemented for allowing a user to register for an account:
* The page will provide input for first name, last name, email, password, and confirm password
* The page will prevent new users from creating an account with any empty fields.
* The page will prevent users from creating an account with a false email
* The page will prevent users from creating an account with passwords that do not match
* The page will save the users information to the database

*Logging into an account*

By the end of sprint 1 the following will be implemented to allow a user to login to an account:
* The page will ask for a user's email and password
* The page will verify that the inputted email and password are valid, and match what is in the database
* If the password does not match the email, or the password is incorrect, the page will ask for another attempt

*View a Visualization*

By the end of sprint 1 the following will be implemented for allowing a user to view a visualization of the block chain:
* 
### Testing Methodology
The team will perform an alpha test on the pages to verify that each functionality listed above is implemented correctly. The three pages that will be used for testing are the login page, the create account page, and the view visualization page. Additionally, fake accounts will be used for testing purposes to verify that the login and create an account functionalities are working properly. Most of the functionalities can be verified by whether or not the page can save an account, or if the page can verify a password. 
***