# Urban Company AI Discovery Engine

An AI-powered customer feedback analysis workflow designed to identify customer intent, post-service behaviour, repeat-booking signals, retention barriers, and unmet needs.

## Overview

The AI Discovery Engine transforms manually submitted customer feedback into structured research insights using Postman, Make, an AI prompt, and Google Sheets.

## Workflow

1. **Input – Postman:** Submit customer feedback through a JSON POST request.
2. **Processing – Make:** Receive feedback through a webhook and analyse it using the AI prompt.
3. **Structuring – JSON:** Parse the AI response into structured fields.
4. **Output – Google Sheets:** Store the analysis for review and validation.

## Functional Test Cases

| Test ID | Scenario | Expected Classification |
|---|---|---|
| TC01 | Confirmed cross-category repeat booking | Confirmed repeat |
| TC02 | Negative experience with explicit non-repeat intention | No repeat |
| TC03 | Warranty revisit without a new booking | No repeat |

All three manually designed functional test cases passed. This is a limited functional validation result, not a general AI accuracy claim.

## How to Test

1. Download the Postman collection JSON from this repository.
2. Import it into Postman.
3. Configure the `make_webhook_url` collection variable with an authorised Make webhook URL.
4. Open a test request and click **Send**.
5. Inspect the Make execution.
6. Check the corresponding structured output in Google Sheets.

## Technology Stack

- Postman – API testing and input submission
- Make – Workflow orchestration
- AI Toolkit – Customer feedback analysis
- JSON – Structured output parsing
- Google Sheets – Data storage and validation

## Scope and Limitations

- Feedback is submitted manually through the webhook.
- The workflow does not autonomously crawl websites or collect reviews.
- Functional tests use illustrative scenarios.
- Further validation on a larger, independently labelled dataset is required before making broader accuracy claims.

## Project Artifacts

- **Postman Testing Collection:** Available in this repository.
- **AI Evidence Log:** [View Evidence Log](https://docs.google.com/document/d/1Orb86sC9y8BCLM6MISF98a39x-Ey7pFJV0iNvhhuJW0/edit?usp=sharing)
- **Structured Output Dataset:** [View Google Sheets](https://docs.google.com/spreadsheets/d/1kjlnjRH9vZnU3SdluX-jExgL_E1wI3YSzOWrSnuhymU/edit?usp=sharing)

