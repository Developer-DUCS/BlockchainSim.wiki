# System Inception
The System Inception Model provides a high-level view of the blockchain simulation Beyond the Block. The model encompasses the initial requirements model and technology plan for the system.

**Beyond the Block System Inception**
* [System Requirements](https://github.com/Developer-DUCS/BlockchainSim/wiki/System-Inception#system-requirements)
  * [Product Users](https://github.com/Developer-DUCS/BlockchainSim/wiki/System-Inception#product-users)
  * [Backlog](https://github.com/Developer-DUCS/BlockchainSim/wiki/System-Inception#backlog)
  * [Use Case Diagram](https://github.com/Developer-DUCS/BlockchainSim/wiki/System-Inception#use-case-diagram)
* [Technology Plan](https://github.com/Developer-DUCS/BlockchainSim/wiki/System-Inception#technology-plan)
  * [Experience Rating Scale](https://github.com/Developer-DUCS/BlockchainSim/wiki/System-Inception#experience-rating-scale)
* [Initial Architecture](https://github.com/Developer-DUCS/BlockchainSim/wiki/System-Inception#initial-architecture)
# System Requirements

## Product Users
| **User** | **Description**|
| :----------------- | :---------------- |
| Creator | User who will have an account and be allowed to create blockchains. |
| General User | User who will have access to basic creation tools and be invited to saved blockchains by a creator |
| Developer | User who has access to server side functions. Generally the development team. |

## Backlog
| **Label** | **User Story** |
| :----------------- | :---------------- |
| Make an account. | As a Creator I want to be able to create an account so I can interact with the app with the settings I choose. |
| Login | As a Creator I want to be able to login so I can save block chain data that I have made. |
| View and change contents of individual blocks. | As a User I want to be able to view and change the contents of a specific block. |
| View a visualization  | As a User I want to be able to visualize the blockchain simulation to allow for the concept to be better understood. |
| Save blockchain data | As a Creator I want to save my blockchain so I can access it at a later time. |
| Randomly generate block data based on parameters | As a Creator I want to be able to create an account so I can interact with the app with the settings I choose. |
| Generate Blockchain | As a Creator I want to be able to create a blockchain so I can properly simulate blockchain technology. |
| Change scripting language | As a Creator I want to be able to change the parameters of my created blockchain. |
| Change verification method | As a Creator I want to be able to change the parameters of my created blockchain. |
| Manually input block data| As a Creator I want to manually input blockchain data in order to simulate specific instances of when blockchain is used. |
| Share projects with other users | As a Creator I want to be able to share my blockchain projects with other users. |
| Interact on other users' projects | As a User I want to be able to interact with blockchain projects that I have been invited to. |
| Add a new block | As a User, I want to be able to add a new block to the blockchain I created. |
| Create a user tutorial| As a user, I want to be able to learn about blockchain with specific info pages.|
## Use Case Diagram
![Use Case Diagram](https://github.com/Developer-DUCS/BlockchainSim/blob/main/images/BtB_UseCaseDgmUpdated.jpg)
# Technology Plan
### Web Development
The technologies we decided to use are preceded by an asterisk.
| Technology | Experience |
| :----------------- | :---------------- |
| Angular | Small Scale | 
| *React | Small Scale |
| Ruby on Rails | Small Scale | 
| Vue | None |  
| Javascript | Moderate | 
| Bootstrap Framework | Moderate | 
| Java | Small Scale | 
| HTML 5 | Moderate |  

### Web Server Scripting
| Technology | Experience |
| :----------------- | :---------------- |
| *Node.js | Small Scale |
| PHP | Tutorial | 
| Ruby | Small Scale | 
| Python | Moderate | 

### Database
| Technology | Experience |
| :----------------- | :---------------- |
| *MySQL | Tutorial | 
| SQLite | None | 
| Mongo | Tutorial | 

### Experience Rating Scale
|Rating Value | Description |
| :----------------- | :---------------- |
|None | No experience using the technology.|
|Tutorial |	Have worked through tutorials on the technology or have used the technology in a class.|
|Small Scale | Have completed a project for a class using the technology or completed a small program on your own to learn the technology.|
|Moderate | Have used the technology in more than one class or have used it in some job.|
|Extensive | Have used the technology extensively in a professional setting.|

# Risk Analysis
The Risk analysis that follows is based upon the analysis on the following page. [Risk analysis worksheet](https://github.com/Developer-DUCS/BlockchainSim/wiki/SysInceptionRAWorksheet)

### Technical Risk Severity
| ID | Technical Risk | Bus-Usrs | Bus-Val |
| -- | -------------- | -------- | ------- |
| Tech-R-1 | Limited knowledge of blockchain technologies | H | H | 
| Tech-R-2 | The app is susceptible to cross-site scripting attack. | H | H | 
| Tech-R-3 | SQL injection attacks | H | H | 
| Tech-R-4 | Inadequate testing does not cover requirements. | H | H | 
| Tech-R-5 | Tools needed for the project are new. | M | M | 
| Tech-R-6 | Time for the developers to work on the project is limited due to the demands of their class/work schedules. | M | M | 

### Business Goals
| ID | Business Goal | Description |
| -- | ------------- | ----------- |
| Bus-Usrs | Get users interested in the technologies of blockchain. | The goal is to pull the user into the study of blockchains by creating an interactive and easy-to-use simulation/learning environment. |
| Bus-Val | Allow instructors and users to create a great learning experience. | In order to teach a broad group of individuals/instructors how to use the blockchain simulation as learning material. |

### Risk Mitigation Plan
| ID | Risk | Mitigation | 
| -- | ---- | ---------- |
| Tech-R-1 | Limited knowledge of blockchain technologies | Schedule for and work through tutorials/books. |
| Tech-R-2 | The app is susceptible to cross-site scripting attack. | Follow OWASP guidelines to prevent and test |
| Tech-R-3 | SQL injection attacks | Follow OWASP guidelines to prevent and test |
| Tech-R-4 | Inadequate testing does not cover requirements. | Make testing a priority |
| Tech-R-5 | Tools needed for the project are new. | Schedule for and work through tutorials/books. |
| Tech-R-6 | Time for the developers to work on the project is limited due to the demands of their class/work schedules. | Use calenders and allocate specific time periods to work on the project. |

## Initial Architecture
![Initial Arquitecture Diagram](https://github.com/Developer-DUCS/BlockchainSim/blob/main/images/initialArchitecture1.jpg)