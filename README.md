# Sanger Learning Center: Find Your Service Quiz

A short decision-tree quiz that points students to the right Sanger service.

## Decision tree

```mermaid
flowchart TD
  I["Intro: Thank you for connecting with Sanger! We cannot wait to work with you! Did we mention it's free?!"] --> Q1{"Let's get some Sanger in your life.<br/>What do you need help with?"}
  Q1 -->|"A: Concepts, problems, or content"| A{"What style would you prefer?"}
  Q1 -->|"B: Academic skills or strategies, or feeling overwhelmed"| B{"What type of student are you?"}

  A -->|"A1: Individual support"| A1["Appointment Tutoring"]
  A -->|"A2: Group support"| A2["Small Group Tutoring<br/>Drop-In Tutoring<br/>Supplemental Instruction<br/>Math Reviews and Refreshers"]

  B -->|"B1: Grad student"| B1["Learning Specialist"]
  B -->|"B2: Undergrad student"| B2{"What style would you prefer?"}

  B2 -->|"Individual support"| B21["Recurring Academic Coaching<br/>One-Time Academic Coaching"]
  B2 -->|"Group support"| B22["Workshops<br/>Productivity Groups"]

  classDef result fill:#BF5700,stroke:#8F4200,color:#fff;
  classDef question fill:#fff,stroke:#BF5700,color:#333F48;
  class A1,A2,B1,B21,B22 result;
  class Q1,A,B,B2 question;
```

## Editing the quiz

All wording, links, and options live in the `EDIT YOUR CONTENT HERE` block near the bottom of `index.html`. Colors and fonts are the `:root` variables at the top.
