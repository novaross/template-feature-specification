# Name of the Feature

author, date

_This template contains explanations for each section._  
_Keep the titles and replace explanations with actual content_

## Introduction

The purpose of the introduction section is to onboard the readers of the document and to provide context.  
Shortly describe the contents of this document, and any relevant background information.  
Shortly describe the motivation for developing this feature, why it is required and how it addresses the needs of the users.  
The introduction section can be expanded to provide any additional information as required by your organization. For example team dependencies, priority, relevant stakeholders etc...

## Press Release

Writing a fictional press release is a software development approach in which teams "work backwards". By writing a fake press release, team members envision the feature as if it already exists before even starting the development process. The goal of this approach is to shift developer perspective from writing code to building a product that delivers most value to the customer.

The core of this approach is implemented by writing a fictional press release that describes the feature, its benefits, and the problem it solves for the customer. Writing a press release makes you think about the experience of the user when he is interacting with the feature and not about the technical details of implementing it.

Use below template to write the fictional press release for the feature:

- Product or Feature name: A clear and concise name for the product or the feature.
- Target Users: Who is this feature intended for?
- Problem Statement: What problem does this feature solve for the customer?
- Benefits: What are the key advantages for the customer?
- Call to Action: What do you want the customer to do after reading the press release?
- FAQ (optional): Addressing potential questions about the provided functionality.

Further down the development lifecycle, the fictional press release can be updated to describe the actual functionality and act as a real press release which can be published to the users together with the feature.

## Functional Specification

Functional specification describes what functions a system or component must perform.  
It describes the expected behavior of the system from the user's perspective, requested properties of the system, inputs and outputs.  
Functional specification does not define the inner workings of the proposed system or a feature; it does not include specification of how the described functionality will be implemented.

For QA engineers, the functional specification acts as the reference for how the implemented feature is supposed to work. It represents the desired state versus the actual observed behavior of the system.

Include the following sub sections as part of the functional specification:

- Functional requirements
- Non functional requirements
- User stories
- UI/UX design (if applicable)

It is advised to use visual diagrams (Mermaid) to describe the system and the feature.  
Diagrams applicable for the functional specification include use case diagrams, user journey maps, wireframes, mockups, etc...

### Functional Requirements

This is an optional section which can be used to capture any functional requirements as provided by the users. This can be filled in during initiation phase of feature development. Remove this section if it is not relevant.

### Non Functional Requirements

This is an optional section to document the non functional requirements for the feature.  
Remove this section if it is not relevant.

### US1: Name of the User Story

Functional specification consists of a set of user stories which describe the interactions between users and the system.  
Create a separate H3 section for each of the user stories which need to be developed as part of current feature. Numbering the user stories allows clear communication and easy reference.

When working with coding agents like copilot-cli or claude-code, numbered user stories become easy to reference by their number in prompts:  
`Create a detailed plan to implement us1 as defined in @features/my-feature.md`

## Technical Specification

Technical specification describes how the system or the feature is implemented.  
Use this section to document system or feature architecture, high level and detailed design, definition of main system components, communication patterns, contracts, data models and any other technical considerations and details required for the implementation of the feature.

### Architecture Overview

If applicable, attach architecture diagrams which to visualize system components.  
Consider working with Mermaid diagrams in md files.  
Alternatively, attach images from diagrams created in draw.io.

### APIs and Contracts

Create API documentation for all new and updated endpoints.  
Describe communication patterns (sync/async) between the system components.  
Optionally add references to Open API specification YAML files.  
Remove this section if it is not relevant.

### Models and Entities

Provide documentation and structure of models, entities, database schemas, and migration strategies.  
Remove this section if it is not relevant.

## Testing Strategy

Use this section to describe how the new feature is to be tested.  
Describe which other parts of the system might be affected by implementing this feature.  
If applicable, create list of test scenarios and test cases which can be identified at the time of writing this document.

## References

List any relevant resources which were used during research and preparation of the solution.  
This can include links to articles, blog posts and any other documentation which is required for better understanding.

For example:

- [Feature Specification Template](https://github.com/novaross/template-feature-specification/blob/main/feature-specification-template.md)
- [Medium Article](https://medium.com/@novaross/yet-another-feature-specification-template-2e9407b643a7)
- [Working Backwards](https://www.productplan.com/glossary/working-backward-amazon-method/)
- [Use case diagram](https://en.wikipedia.org/wiki/Use_case_diagram)
- [Mermaid Diagram](https://mermaid.js.org/)
- [Writing Good User Stories](https://www.atlassian.com/agile/project-management/user-stories)
- [How to write a good user story](https://miro.com/agile/how-to-write-good-user-story/)
- [How to create test scenarios](https://www.browserstack.com/guide/how-to-create-test-scenarios)
- [Architectural Decisions](https://adr.github.io/)

## Meeting Minutes and Architecture Decision Records

Use this section to capture meeting minutes, discussions and various decisions that were made with regards to this feature.  
Over time, meeting minutes and ADR provide valuable information and insight as to why and by whom certain decisions were made.

### Date, Purpose

Title example: 08.03.2026, Update Spec Template  
Attendees: Names of participants who attended the meeting  
Summary of topics and discussion held during the meeting  
Decisions that were made during the meeting  
Action items which were recorded during the meeting
