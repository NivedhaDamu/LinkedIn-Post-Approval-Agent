# LinkedIn Post Approval Agent
### Multi-Agent AI Content Generation with Human-in-the-Loop Approval

An intelligent content automation workflow built with **n8n, OpenAI, Gmail, and Google Sheets** that streamlines LinkedIn post creation through a two-agent architecture and a human-controlled approval process.

The system separates content generation from content review, then introduces a human approval checkpoint before persisting the final output. This ensures that AI-generated content is reviewed and explicitly authorized before it enters the approved content repository.

---

## 1. Project Overview

Creating engaging professional content consistently requires time, creativity, and careful review.

This project addresses that challenge by implementing an automated content generation and approval pipeline.

Two specialized AI agents collaborate to produce and refine LinkedIn content. The final output is sent to the user through Gmail, where the user can approve or reject the content.

Only approved posts are stored in Google Sheets.

### Key Objectives

- Automate LinkedIn content drafting.
- Separate content generation and quality review into independent AI agents.
- Implement human approval before saving generated content.
- Introduce conditional workflow execution based on approval decisions.
- Maintain a structured record of approved content.

---

## 2. System Architecture

```text
              USER INPUT
                  |
                  v
          n8n Form Trigger
                  |
                  v
            WRITER AGENT
          (Content Generation)
                  |
                  v
           REVIEWER AGENT
          (Content Evaluation
             & Refinement)
                  |
                  v
          GMAIL APPROVAL
          (Human Decision)
                  |
                  v
              IF NODE
                  |
             +----+----+
             |         |
          APPROVE    REJECT
             |         |
             v         v
       GOOGLE SHEETS   END
       (Append Row)  (No Save)
```

### Workflow Components

| Component | Responsibility |
|---|---|
| Form Trigger | Captures the user's LinkedIn post topic |
| Writer Agent | Generates the initial LinkedIn post |
| Reviewer Agent | Evaluates and improves the generated draft |
| Gmail | Sends the reviewed content for human approval |
| IF Node | Evaluates the approval decision |
| Google Sheets | Stores approved posts in a structured format |

---

## 3. Multi-Agent Architecture

The workflow uses two independent AI agents with clearly defined responsibilities.

### Agent 1 – Writer Agent

**Purpose:** Generate an engaging LinkedIn post based on the submitted topic.

Responsibilities:
- Create an attention-grabbing opening hook.
- Generate a LinkedIn post of 120–150 words.
- Include one clear call to action.
- Use a maximum of three relevant hashtags.
- Return the generated post without additional commentary.

### Agent 2 – Reviewer Agent

**Purpose:** Evaluate and refine the Writer Agent's output.

Responsibilities:
- Evaluate the opening hook.
- Assess content clarity.
- Review the effectiveness of the call to action.
- Score the post against these criteria.
- Rewrite its weakest section.
- Return the final refined LinkedIn post.

**Architecture principle:** Each agent has a distinct role and its own connected chat model, ensuring that content generation and content review are handled as separate stages.

---

## 4. Human-in-the-Loop Approval

A key feature of this workflow is the integration of human decision-making into an otherwise automated AI pipeline.

After the Reviewer Agent completes its task:

1. The final LinkedIn post is sent to the user's Gmail account.
2. The workflow pauses and waits for a response.
3. The user reviews the generated content.
4. The user selects either Approve or Reject.
5. The IF node evaluates the response and routes execution accordingly.

### Conditional Execution

| Decision | Execution Path | Result |
|---|---|---|
| Approve | TRUE | Post is saved to Google Sheets |
| Reject | FALSE | Workflow ends without saving |

This approach prevents unapproved AI-generated content from entering the approved content repository.

---

## 5. Data Storage – Google Sheets

Approved LinkedIn posts are stored in Google Sheets using the Append Row operation.

### Data Schema

| Field | Description |
|---|---|
| Date | Date of approval |
| Topic | Original user-submitted topic |
| Final Post | Reviewer Agent's refined content |
| Status | Approval status |

Only records that pass the approval condition are stored.

---

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration and automation |
| OpenAI Chat Model | Language generation and content evaluation |
| AI Agent Nodes | Specialized content generation and review |
| Gmail | Approval notification and response handling |
| Google Sheets | Structured content storage |

---

## 7. Implementation Highlights

- **Multi-Agent Collaboration:** Two specialized agents perform separate tasks in a sequential workflow.
- **Prompt Engineering:** Role-specific instructions guide content generation and evaluation.
- **Human-in-the-Loop (HITL):** Human approval is required before content is stored.
- **Conditional Routing:** IF logic controls the approved and rejected execution paths.
- **Workflow Persistence:** Approved content is recorded in Google Sheets.
- **Execution Control:** Gmail's wait-for-response operation pauses the workflow until a decision is received.

---

## 8. Testing and Validation

The workflow was tested using both approval scenarios.

| Test Scenario | Expected Behaviour | Result |
|---|---|---|
| Form submission | Capture the topic | Passed |
| Writer Agent | Generate LinkedIn draft | Passed |
| Reviewer Agent | Refine generated content | Passed |
| Gmail approval | Send Approve / Reject options | Passed |
| Approval response | Pause until user decision | Passed |
| Approve scenario | Append approved post to sheet | Passed |
| Reject scenario | Prevent saving the post | Passed |

**Validation outcome:** Both approval and rejection paths executed successfully during testing.

---

## 9. Project Structure

```text
LinkedIn-Post-Approval-Agent/
│
├── LinkedIn_Post_Approval.json
│
├── Screenshots/
│   ├── workflow_architecture.png
│   ├── gmail_approval.png
│   └── google_sheets_output.png
│
└── README.md
```

---

## 10. Business Value

This workflow demonstrates how AI agents can be integrated into business processes without removing human oversight.

Potential applications include:

- Social media content creation.
- Marketing content review.
- Internal communication approval.
- AI-generated email review.
- Content quality control workflows.

The architecture can be extended to support additional reviewers, content categories, approval stages, and publishing integrations.

---

## 11. Future Enhancements

- Add multiple review iterations based on feedback.
- Introduce configurable content tone and writing styles.
- Maintain a history of rejected posts and reviewer feedback.
- Integrate LinkedIn publishing after explicit approval.
- Add automated notifications and approval tracking.
- Introduce content quality thresholds before human review.

---

## 12. Key Takeaway

This project demonstrates the practical implementation of **Multi-Agent AI Systems, Workflow Automation, Conditional Logic, and Human-in-the-Loop Architecture**.

Rather than allowing AI to make the final decision independently, the workflow establishes a controlled process in which AI generates and refines content while humans retain approval authority.

**AI generates. AI reviews. Humans decide. Automation executes.**

---

