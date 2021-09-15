## Sprint Inception

* [Sprint 1 Inception](https://github.com/Developer-DUCS/BlockchainSim/wiki/Sprint-1-Inception)
> * [Planning poker results](#Planning-poker-results)
> * [Requirements](#Requirements)
>> * [User Story](#User-Story)
>> * [Backlog](#Backlog)
>> * [Sprint 1 Use Case Diagram](#Sprint-1-Use-Case-Diagram)
>> * [Actor Details](#Actor-Details)
>> * [Abuse Case Diagram](#Abuse-Case-Diagram)
>> * [Abuse Cases](#Abuse-Cases)
> * [Technology Plan](#Technology-Plan)
> * [Risk Analysis](#Risk-Analysis)
> * [Architecture For Sprint 1](#Architecture-for-Sprint-1)

***


## Planning Poker Results
 Planning poker used to decided the number of story to adress during sprint 1 and their difficulty. We assigned a 16 as a max difficulty total for this team to adress.
| **User Story** | **Planning Poker points difficulty** | **Total** |
| ----- | ----- | ---- |
| Create an Account | 3pt | |
| LogIn into an Account | 3pt | |
| Create Visualization | 8pt | **14 pt** |

### Backlog
| Label | User Story |
| ----- | ----- |
| Make an Account | As a Creator I want to be able to create an account so I can interact with the app with the settings I choose. |  
| Login | As a Creator I want to be able to login so I can save block chain data that I have made. |  
| View a visualization | As a User I want to be able to visualize the blockchain simulation to allow for the concept to be better understood. |  

### Sprint 1 Use Case Diagram
![Sprint 1 Use Case Diagram](https://github.com/Developer-DUCS/BlockchainSim/blob/main/images/BtB_UseCaseDgm_Sp1.jpg)

### Actor Details
| Actor | Description |
| ----- | ----- |
| Creator | A Creator is anyone who makes an account in order to create their own blockchain simulations. |

### Abuse Case Diagram
![Abuse Case Diagram](https://github.com/Developer-DUCS/BlockchainSim/blob/main/images/BtB_AbuseCaseDgm.jpg)

### Abuse Cases 
| **Label** | **Abuse Case Story** |
| --- | --- |
| Exploit Extraneous Functionality | As a **Server Attacker**, I seek to exploit development code left in the application in order to gain access to the functionality of the app's backend systems. | 
| Hijacked Redirect | As a **Server Attacker**, I want to redirect to an un-validated page, to which I do not have access. | 
| Exploit a Security Misconfiguration | As a **Security Prober**, I want to scan the backend of the blockchain simulation system looking for the use of default port numbers, the use of default accounts, or the use of default passwords for applications or system services so that I can devise a way to infiltrate the system.| 
| Exploit Development Code | As a **Backdoor Searcher**, I want to look for backdoors in the reverse engineered blockchain simulation left by code developers so that I can formulate an attack on either the front end or back end of the product.  |
---


## Technology Plan
These are the technologies that will be utilized to build the back and front end necessary on Sprint 1.

### Web Development
| Technology | 
| ----------- |
| HTML |  
| CSS |  
| Javascript |  

### Web Server Scripting
| Technology | 
| ------- |
| Node.js |  

## Risk Analysis
| Risk | Migation |
| ----- | ----- |
| Limited knowledge of blockchain technologies | Schedule for and work through tutorials/books. |
| Tools needed for the project are new. | Schedule for and work through tutorials/books. |
| Time for the developers to work on the project is limited due to the demands of their class/work schedules. | Use calenders and allocate specific time periods to work on the project. |
## Architecture for Sprint 1
![Sprint 1 Architecture](https://github.com/Developer-DUCS/BlockchainSim/blob/main/images/initialArchitecture1.jpg)
