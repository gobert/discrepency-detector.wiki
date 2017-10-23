## Interaction diagram between the web-services
![Communication with external services](https://user-images.githubusercontent.com/1684807/31886130-5e826642-b7f3-11e7-9ab0-8c60abb44e38.png)

This repository is the code base for ```discrepency-detector```: the web service in yellow.

## Class Diagram
![Communication with external services](https://user-images.githubusercontent.com/1684807/31893246-5c008c9c-b80b-11e7-965f-e30f800e2b36.png)

There is:
* A parent class **Ad**;
  * and 2 children classes **AdImport** and **AdFromServer** that represents respectively an Ad on the App or on the AdServer;
* a class **AdLink** that represents a link between an AdImport and an AdFromServer: it represents that it's the same ad.

There is also an **AdLinker** class that is responsible for linking the AdImport with the AdFromServer. It's represented by the following object diagram:

![Communication with external services](https://user-images.githubusercontent.com/1684807/31893357-a40cda7c-b80b-11e7-9fbf-85b0be695a12.png)
