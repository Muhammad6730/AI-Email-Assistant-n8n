# AI Email Assistant

## Overview

AI Email Assistant is an AI-powered email automation workflow built with n8n. It receives email-related information through a form, sends the submission to an OpenAI model for analysis, processes the generated response, and uses conditional logic to route the workflow to the appropriate Gmail action.

## How It Works

### Form Submission

The workflow starts when a form is submitted. The submitted information becomes the input for the automation.

### AI Processing

The submitted information is passed to an OpenAI model. The model analyzes the provided information and generates a response.

### Parse AI Response

The generated AI response is processed by a parsing step so that the result can be evaluated by the workflow's decision logic.

### Conditional Decision

The parsed AI response is evaluated by an IF condition, which determines the appropriate email-handling path. The workflow can use the AI-generated result to distinguish between different email-handling conditions, such as priority and non-priority cases.

### Gmail Actions

The workflow contains two Gmail `Send a message` actions. Depending on the conditional result, the workflow executes the corresponding Gmail action.

## Workflow Architecture

```text
Form Submission
      |
      v
AI Model
      |
      v
Parse AI Response
      |
      v
IF Condition
    /       \\
 TRUE      FALSE
  /           \\
Gmail       Gmail
Send        Send
```

## AI-Powered Processing

The OpenAI model analyzes the information submitted through the form and generates a response. The parsing step prepares that response for the workflow's conditional logic, allowing the automation to use the AI-generated result when selecting the next action.

## Conditional Email Handling

The parsed AI result is evaluated through a conditional branch, and the outcome determines which Gmail action is executed. The workflow can use the AI-generated result to distinguish between different email-handling conditions, such as priority and non-priority cases.

## Key Features

- Form-triggered automation
- AI-powered email analysis
- OpenAI integration
- AI response parsing
- Conditional workflow logic
- Gmail integration
- Automated email sending
- Two-path email handling

## Technologies & Integrations

| Technology / Service | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| OpenAI | AI-based analysis and response generation |
| Form Trigger | Collects the initial submitted information |
| Code / Parsing Step | Processes the AI response |
| IF Condition | Controls workflow branching |
| Gmail | Sends the resulting email |

## Use Cases

- Processing incoming email-related requests
- AI-assisted email analysis
- Separating different types of email requests through conditional logic
- Automated Gmail responses
- Reducing manual email handling

## Workflow Screenshot

![AI Email Assistant](AI%20Email%20Assistant.png)


