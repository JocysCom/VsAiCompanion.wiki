# AI Access and Execution Levels in Applications

The modern landscape of application development increasingly integrates artificial intelligence (AI) not merely as an external consultant but as an integral component with the capability to perform tasks akin to a human user. This paradigm shift necessitates the development of systems that can meticulously define and manage the access levels of AI within applications. It is crucial that only trusted and vetted AI is employed given the range of permissions from no access to full user-equivalent access. The system designed for these applications ensures that the AI can operate safely and effectively, from reading internal data to executing operations previously reserved for human operators.

## Overview

Application allows different access levels, ranging from having no permissions at all to possessing full permissions identical to those of a human user.

## Risk Level

The `Risk Level` consists of several distinct values, each representing a unique level of access and capabilities afforded to AI:

- **Unknown**: This level signifies an unspecified or unidentified state of access. It is typically used as a default value before the actual access level is determined.

- **None (Read Internal)**: At this level, AI is limited to only reading data within the application. It cannot modify any data or access external sources, ensuring a high degree of data integrity and security.

- **Low (Write Internal)**: AI with this level of access can write or modify data within the application. While still restricted to internal data, the ability to alter data introduces a need for careful consideration of which AI is granted this level.

- **Medium (Read External)**: This level allows AI to read external data sources outside of the application. It extends the AI's capabilities to integrate and process data from beyond the application's immediate environment, enhancing its functional breadth.

- **High (Write External)**: At the high level, AI can modify external data sources outside the application. This extensive level of access permits AI to influence or change data in external systems, necessitating stringent security measures.

- **Critical (Full Access)**: The most privileged level, 'Critical,' endows AI with full access, equivalent to a user, including the ability to run applications and scripts. It represents the pinnacle of trust and capabilities within the system, reserved for only the most trusted and vetted AI.

## Conclusion

The introduction of the `Risk Level` within applications underscores the importance of a systematic and secure approach to AI integration. By defining explicit permissions and access levels, developers can ensure that AI components operate within their intended boundaries, safeguarding both the application and its data. As AI continues to evolve and take on more complex roles within applications, the principles encapsulated by the `Risk Level` will remain paramount in fostering trust and reliability in AI-driven systems.