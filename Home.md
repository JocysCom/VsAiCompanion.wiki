# Concept

This application is built on the idea that Artificial Intelligence (AI) should be treated like a team member rather than just a simple tool. This perspective demands that security measures focus on the AI itself, not just the application it's part of. Imagine hiring a person to operate a piece of heavy machinery: you evaluate and trust the operator, not just the machinery. The same principle applies to AI.

## AI Access and Execution Levels 

In the realm of application development, artificial intelligence (AI) is increasingly being integrated not just as a tool but as an essential component that can perform tasks much like a human does. It's essential to use only AI that has been thoroughly checked and trusted, especially since it might have various permissions, from none to having full access similar to a human user.

<img alt="Sci-Fi: Star Trek: Data and Jean Luc Picard" src="/JocysCom/VsAiCompanion/wiki/Home/star_trek_data_and_jean_luc_picard.jpg" width="256" height="144"> <img alt="Sci-Fi: The Orville: Issac and captain Ed Mercer" src="/JocysCom/VsAiCompanion/wiki/Home/orville_issac_and_captain_ed_mercer.jpg" width="256" height="144"> <img alt="Real Life: Elon Musk as Tesla Optimus" src="/JocysCom/VsAiCompanion/wiki/Home/real_life_elon_musk_and_tesla_robot.jpg" width="256" height="144">

## Overview

The application provides AI with varied access levels, from zero permissions to having the same full permissions that a human user has.

<img alt="Manage access risk level" src="/JocysCom/VsAiCompanion/wiki/Home/ai_companion_access_risk_level.png">

## Risk Level

The `Risk Level` categorizes the types of access and capabilities AI can have:

- **Unknown**: Indicates an AI with access or capabilities that are not specified or identified.

- **None (Read Internal)**: AI is limited to only reading data within the application.

- **Low (Write Internal)**: AI can alter or add to data within the application.

- **Medium (Read External)**: AI has the ability to read data from external sources outside the application.

- **High (Write External)**: AI can change data in external sources outside of the application.

- **Critical (Full Access)**: AI gains full access, on par with a human user, capable of running applications and scripts.

## Conclusion

The creation of the `Risk Level` framework for applications highlights the necessity for a deliberate and secure method to integrate AI. By setting clear permissions and access levels, developers can ensure that AI functions within its designated scope, protecting both the application and its data. As AI's role in applications becomes increasingly sophisticated, adhering to the `Risk Level` principles is crucial for maintaining trust and reliability in AI-based systems.