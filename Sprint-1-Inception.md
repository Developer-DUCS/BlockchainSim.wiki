## Sprint Inception

* [Sprint 1 Inception](https://github.com/MCS-Drury/SE-Spr2021-Big-Brain-Ducks/wiki/Sprint-1-Inception)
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




### Planning Poker Results

[Planning Poker original file](https://github.com/MCS-Drury/SE-Spr2021-Big-Brain-Ducks/blob/main/Documents/planningpoker-results.csv)

## Requirements

### User Story
| User Story | Description | Acceptance Criteria | Story Points |
| ----- | ----- | ----- | ----- |
| As a shopper I would like to request a pickup/delivery. | An essential function of this app will be for shoppers to request a pickup and delivery from a store. | This will require more forms and encryption, but it will not be as difficult as the login. | 13 |

### Backlog
| Label | User Story |
| ----- | ----- |
| Request a Delivery | As a Shopper, I would like to be able to request for my chosen items to be delivered to my desired address. |

### Sprint 1 Use Case Diagram
![Use Case Diagram](https://github.com/MCS-Drury/SE-Spr2021-Big-Brain-Ducks/blob/main/Images/BBD_Sp1_UseCase.png)

### Actor Details
| Actor | Description |
| ----- | ----- |
| Shopper | A shopper is a person who uses the app to request pick up and delivery of items that they shopped and paid for. |

### Abuse Case Diagram
![Use Case Diagram](https://github.com/MCS-Drury/SE-Spr2021-Big-Brain-Ducks/blob/main/Images/BBD_Abuse_Case.png)

### Abuse Cases
| Label | Abuse Case Story |
| ----- | ----- |
| Command/Query Injection | As a Hacker I want to exploit input fields to send custom scripts to the database of the app |
| Attack the Web Server | As a Server Attacker I want to exploit a vulnerability in the app or website to launch an attack on the apps backend web services |
| Exploit Development Code | As a Backdoor Searcher I want to look for backdoors in the reverse engineered App left by code developers so that I can formulate an attack on the product |


## Technology Plan
| Technology | Experience Rating|
| ----------- | ----------- |
| **Web Development** | |
| Html | Journeyman |
| CSS | Journeyman |
| JavaScript | Journeyman |
| React Native | Novice |
| **Databases** | |
| MongoDB | Apprentice |
| MySQL | Apprentice |

## Risk Analysis
| Risk | Migation |
| ----- | ----- |
| Limited Experience developing apps | Separate and work on different tutorials online for different languages and software |
| Time is limited due to class and work load | Use daily planning techniques and set aside specific times to work on the project. |
|Security Weakness causes system failure | Create a proper testing plan and use risk analysis in each phase. |
## Architecture for Sprint 1
![Use Case Diagram](https://github.com/MCS-Drury/SE-Spr2021-Big-Brain-Ducks/blob/main/Images/BBD_Sp1_Inception_Arch.png)

