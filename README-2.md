# Multi-Agent LinkedIn Post Generator

An n8n-based AI workflow that generates, reviews, and stores LinkedIn posts with Human-in-the-Loop (HITL) approval.

## Workflow Diagram

```mermaid
flowchart TD
    A[On Form Submission: Topic] --> B[Writer Agent]
    B --> C[Reviewer Agent]
    C --> D[Gmail: Send and Wait for Approval]
    D --> E{Approved?}
    E -->|True| F[Google Sheets: Append Row]
    E -->|False| G[End: Do Not Save]
    F --> H[End: Post Saved]
    M1[OpenAI Chat Model] -.-> B
    M2[OpenAI Chat Model] -.-> C
    S1[Simple Memory] -.-> B
    S2[Simple Memory] -.-> C
```

## Implementation Steps

1. **Form Trigger:** Collect the LinkedIn post topic through an n8n web form with a required `Topic` field.
2. **Writer Agent:** Generate a 120–150-word LinkedIn post with an engaging hook, one call to action (CTA), and a maximum of three hashtags.
3. **Reviewer Agent:** Evaluate the hook, clarity, and CTA, improve the weakest part, and return the final post.
4. **Human-in-the-Loop (HITL):** Send the reviewed post through Gmail for human approval, with a one-day response limit.
5. **Conditional Branching:** Use an IF node to check whether `{{ $json.data.approved }}` is true.
6. **Google Sheets Integration:** Append approved posts with the topic, final content, approval status, and timestamp.
7. **Workflow Completion:** End without saving if the post is rejected. Verify timeout behavior separately during testing.

## Technology Stack

- n8n — workflow orchestration
- OpenAI LLM — content generation and review
- AI Agents and Simple Memory — agent processing and optional session context
- Gmail — human approval
- Google Sheets — approved content storage

## Google Sheets Mapping

Create the following headers in the first row. Configure the Google Sheets node with **Append Row** and **Map Each Column Manually**.

| Column | Value |
| --- | --- |
| Topic | `{{ $('On form submission').first().json.Topic }}` |
| Post | `{{ $('Reviewer Agent').first().json.output }}` |
| Status | `Approved` |
| Date | `{{ $now.toFormat('yyyy-MM-dd HH:mm:ss') }}` |

Expressions assume the node names and form field match those shown above.

## How to Run

1. Configure OpenAI, Gmail, and Google Sheets credentials in n8n.
2. Open the form trigger, copy the Test URL, and start listening for a test submission.
3. Open the Test URL in a browser and submit a topic, such as **Benefits of Agentic AI in Software Testing**.
4. Open the approval email and approve or reject the reviewed post.
5. Verify that an approved post is appended to Google Sheets and a rejected post is not saved.
6. Publish the workflow and use the Production URL for regular submissions. Protect the form appropriately before sharing it.

## Input and Output

- **Input:** A LinkedIn post topic submitted through the web form.
- **Output:** A reviewed LinkedIn post sent for approval and, if approved, stored in Google Sheets.

## Outcome

An automated multi-agent AI content generation and review system with human approval and centralized content storage. The workflow does not automatically publish posts to LinkedIn.
