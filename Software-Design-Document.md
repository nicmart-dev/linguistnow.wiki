## Table of Contents

1. [What is a Software Design Document](#what-is-a-software-design-document)
2. [When to Create a Software Design Document](#when-to-create-a-software-design-document)
3. [How to Create a Software Design Document](#how-to-create-a-software-design-document)
4. [What Should be Included](#what-should-be-included)
5. [SDD Best Practices](#sdd-best-practices)
6. [External Resources](#external-resources)


# What is a Software Design Document

A Software Design Document describes how a software product is built. The key components of that design include the data, structure of the code, design patterns used, communications and usage patterns.

The SDD is NOT

  a solution document, but it may include a description of the user interface or other behaviors. These should be included in the Solution section of the SDD template.
  a project plan, but it may include discussions of implementation plans. These should be included in the Appendix or in another wiki page.


# When to Create a Software Design Document

A SDD should be created for ALL features and some Stories.


# How to Create a Software Design Document

Generally, an SDD is created by adding a page to the wiki under Architecture & Design
For enhancements to existing functionality, the SDD for a feature may be represented by changes to an existing SDD. This is often the case with XS features which are more frequently independent, minor enhancements to existing functionality. The wiki should be used to draft the SDD. 
If the feature obsoletes a previous SDD, that SDD should also be updated to indicate the change.

A link must be added in the relevant story. Prefer link to be in the Description but links section is also ok.

After the Feature or Story is implemented, the Architecture & Design section should be updated to reflect the current state of the product. In many cases, the original SDD on the wiki is sufficient. The collection of design documents on the wiki represents the detailed design documentation for the product and should be kept up to date.


# What Should be Included

Please consider the following:

1. Is the requirement clear?
2. Are the following attributes well-defined for each design entity?
   a. Identification \(unique name\)
   b. Type \(describing what kind of design entity it is\)
   c. Purpose \(describing why it was introduced, in terms of the requirements\)
   d. Function \(summarizing what the component does\)
   e. Dependencies \(possibly \`none\'; describing the requires or uses relationship\)
   f. Interface \(provided by the design entity\)
   g. Processing \(including autonomous activities\)
   h. Data \(information \`hidden\` inside\)
3. How will testing be handled?
4. How will build/deployment be handled?
5. What will be done for logging or monitoring?
6. Is the architecture complete?
   a. Are all requirements covered?
      i. Trace some critical requirements through the architecture \(e.g. via use cases\).
7. Are the component descriptions sufficiently precise?
8. Are the relationships between the components explicitly documented?
   a. Preferably use a diagram
9. Is the proposed solution achievable?
10. Are cross-cutting issues clearly and generally resolved?
    a. Exception handling.
    b. Initialization and reset.
    c. Memory management.
    d. Security.
    e. Internationalization.
    f. Built-in help.
    g. Built-in test facilities.
11. Are risks or unknowns identified?



# SDD Best Practices

  Use links to information contained elsewhere, don't include it in your design
  Short! Most feature-level SDD's should be under 3 pages and many should be just one.   Succinct - minimize the number of words needed, bullet lists are ideal
  Title should indicate that it is a design


# External Resources

  https://en.wikipedia.org/wiki/Software_design_description