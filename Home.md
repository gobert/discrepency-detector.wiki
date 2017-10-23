## Interaction diagram between the web-services
![Communication with external services](https://user-images.githubusercontent.com/1684807/31886130-5e826642-b7f3-11e7-9ab0-8c60abb44e38.png)

This repository is for the yellow web-service "discrepency-detector"

## Class Diagram
![Communication with external services](https://user-images.githubusercontent.com/1684807/31893246-5c008c9c-b80b-11e7-965f-e30f800e2b36.png)
* Parent class **Ad**
* 2 children classes **AdImport** and **AdFromServer** that represents respectively an Ad on the App or on the AdServer
* **AdLink** represents a link between an AdImport and an AdFromServer: it represents that it's the same ad.

There is also an **AdLinker** that is responsible for linking the AdImport with the AdFromServer. It's represented by the following object diagram:

![Communication with external services](https://user-images.githubusercontent.com/1684807/31886397-6963de6e-b7f4-11e7-953b-d8f7ac0a9797.png)
