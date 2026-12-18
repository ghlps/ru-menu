# RU Menu Project

A Go-based web scraper designed to retrieve and send the daily menu from the Restaurante Universitário (RU) of the Federal University of Paraná (UFPR) to anyone interested.

## Why?

Every day, thousands of people visit the [university website](https://p4e.ufpr.br/ru/cardapio-ru-jardim-botanico/) just to check what’s being served at the RU (Restaurante Universitário) from Monday to Friday. Many even take screenshots to share the menu on WhatsApp.

This project was created to automate that process by sending the menu directly via WhatsApp every evening after the closing hour of the restaurant. It simplifies the daily routine for thousands of people, giving them access to the menu the night before, making it easier to plan and share it in their WhatsApp conversations.

The project also looks for menu changes and whenever there is a change in the previously sent menu, a new formatted menu is sent. So then users don't have to look for updates in the website of the university.

Currently, the project supports **4 different university restaurants**, each with its own menu. Below, you can access each WhatsApp channel to see how everything works from the user perspective. All content is in Portuguese.

RU [Agrárias](https://whatsapp.com/channel/0029Vb3bhFf9sBI5Z3SY9D1F) | RU [Central](https://whatsapp.com/channel/0029VazQCEaEQIarkT6jii2o) | RU [Botânico](https://whatsapp.com/channel/0029VaoDsH20QeaeWkvBcP0Z) | RU [Politécnico](https://whatsapp.com/channel/0029VajNanJEAKWIRxfDnl3I)

## General structure of the project
Right now the project contains three services that runs on Lambdas: [scraper](https://github.com/ghlps/ru-menu-scraper), [sender](https://github.com/ghlps/ru-menu-sender) and a [counter](https://github.com/ghlps/ru-menu-counter) services.

![ru-menu-structure](doc/structure.png)

The whole project is stored in AWS using the infra for different things:
-  EventBridge: cronjob/triggers for primary sends or retries.
- Lambda: runtime of the services.
- DynamoDB: database of the menu scrapped.
- S3: for the WhatsApp session storage.
- CodeBuild: for the CICD with connection with Github


## DAU

Right now, the system has **9756 daily active users** who receive the menu every day.

- Agrárias = 855 users, 0 views today
- Botânico = 2248 users, 0 views today
- Central = 2296 users, 0 views today
- Politécnico = 4357 users, 0 views today

Last updated at 18/12/2026 07:00:12 UTC

## Tech used

- **Go**: The core programming language used for the scraper, counter and sender services.
- **Colly**: A Go scraping framework used for web scraping with powerful parsing capabilities.
- **GoQuery**: A Go library for parsing and manipulating HTML documents.
- **whatsmeow**: A Go library that provides WhatsApp Business API connectivity for sending messages and managing newsletters.

## Data flow

Every workday at 20:00, EventBridge triggers the ru-menu-scraper function, which retrieves the parsed HTML menu and sends it to ru-menu-sender for formatting and delivery to a WhatsApp channel.

`cronjob -> ru-menu-scraper -> ru-menu-sender -> WhatsApp channel`

## Flexible code & modularization

The entire project was designed to be as flexible as possible. Since the university has multiple restaurants, the code and infrastructure were made to be easily adaptable and deployable.

An example can be seen in the diagram, where two restaurants (Politécnico and Botânico) have their own data pipelines.

The database for the WhatsApp profile data and the database used for the scraper status are shared between different restaurant services.

![ru-menu-modules](doc/modules.png)

## AI usage

When a scraped menu contains meals and has changed since the latest stored menu, `ru-menu-scraper` sends its `meals` data to the Google Gemini API. It does not send the full menu JSON or restaurant and date metadata. 

Gemini is prompted to preserve the meal data and add a `calories` string with an estimated kcal range to each meal (for example, `"200-300"`). Models listed in `GEMINI_MODELS` are tried in order; if unset, the scraper uses its default model list.

Before using the response, the scraper checks that it is valid JSON and that no meal fields other than `calories` have changed. This check validates the response structure, not the nutritional accuracy of the estimates. If a request fails or the response fails validation, the scraper logs the issue and continues without calorie estimates.

## CI/CD process

Each function has a buildspec file that provides CodeBuild commands for the correct build and deployment. Functions are deployed to Lambda as zip files.

Go is used for all services compiled to Linux/ARM64 for the AWS Lambda.

## Example of a real menu sent
<img src="doc/real.png" alt="Example of a real menu sent" width="450">

## TODO
- Better testing between each service
- Collector of responses (data analysis, visualization of the menus)