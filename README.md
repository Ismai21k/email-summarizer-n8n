# Email Summarizer Workflow

This project is an automated email summarization workflow built with n8n. It periodically checks for new emails, summarizes them using a generative AI model, and then sends the summary to a specified email address.

## Workflow

The workflow is designed to be simple and efficient, consisting of the following steps:

1.  **Gmail Trigger:** The workflow is initiated by a Gmail trigger that checks for new emails every minute.
2.  **Extract Email Content:** The subject and body of the new email are extracted for processing.
3.  **Summarize with AI:** The extracted email content is then sent to a generative AI model (Google Gemini) to create a concise summary.
4.  **Send Summary:** The generated summary is sent as a new email to a predefined recipient.

Here is a visual representation of the workflow:

![Workflow](workflow.png)

## Components

### Email Summarization

The core of the workflow is the email summarization, which is handled by a Google Gemini model. The model is prompted to provide a clear and concise overview of the main points, highlight important details, and extract key information such as people, dates, and numbers.

![Summarize Email](summarise%20email.png)

### Draft Email

Once the summary is generated, a new email is drafted with the summary as the body and the original subject prefixed with "Summary: ".

![Draft Email](the%20draft%20email.png)

## Setup

To use this workflow, you will need to configure the following:

*   **Gmail Credentials:** You will need to provide OAuth2 credentials for both the trigger and the sending of emails.
*   **Google Gemini API Key:** You will need to provide an API key for the Google Gemini model.
*   **Recipient Email Address:** You will need to specify the email address to which the summaries will be sent.
