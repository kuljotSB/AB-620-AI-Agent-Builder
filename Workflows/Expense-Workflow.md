# Lab 3: Intelligent Expense Approval Using Human-in-the-Loop

## 1. Lab Overview

In this lab, we will build an automated employee expense approval workflow using the Microsoft Copilot harness in Microsoft Copilot Studio.

The workflow will automatically approve low-value expenses and request human approval for expenses exceeding a predefined threshold.

We will use the native Request for information node to collect a manager's decision and resume workflow execution based on the response.

## 2. Learning Objectives

- Understand human-in-the-loop workflows.
- Configure the Request for information node.
- Pause workflow execution for human review.
- Collect structured responses from human reviewers.
- Use human responses in subsequent workflow actions.
- Configure conditional branching.
- Send automated approval and rejection notifications.

## 3. Business Scenario

Nexora wants to automate its employee expense approval process.

The organization has defined the following expense approval policy:

| Expense Amount | Required Action |
|---|---|
| Up to INR 5,000 | Automatically approve |
| Above INR 5,000 | Request manager approval |

For expenses requiring manager approval, the manager must provide:

- An approval or rejection decision.
- Comments explaining the decision.

Once a final decision has been made, the employee receives an email notification.

## 4. Workflow Architecture

```mermaid
flowchart TD
    A[Manual Trigger] --> B{Expense Amount > 5000?}

    B -->|No| C[Send Automatic Approval Email]

    B -->|Yes| D[Request for Information]

    D --> E[Wait for Manager Response]

    E --> F{Manager Approved?}

    F -->|Yes| G[Send Approval Email]

    F -->|No| H[Send Rejection Email]
```

## 5. Prerequisites

- Access to Microsoft Copilot Studio.
- Access to the Microsoft Copilot harness.
- Access to Office 365 Outlook.
- An organizational email account.
- A reviewer account within the same Microsoft 365 tenant.
- Appropriate licensing and connector permissions.

For demonstration purposes, you can use your own organizational email address as both the employee and the manager.

## 6. Create the Workflow

1. Navigate to Microsoft Copilot Studio.
2. Navigate to Workflows.
3. Select New workflow.
4. Open the workflow designer.

**Workflow Name:** Intelligent Expense Approval

**Workflow Description:**

Automatically processes employee expense requests, requests human approval for expenses exceeding the configured threshold and sends approval or rejection notifications.

## 7. Configure the Workflow Trigger

Configure a manual trigger with the following inputs:

| Input Name | Data Type | Description |
|---|---|---|
| EmployeeName | Text | Name of the employee |
| EmployeeEmail | Text | Employee email address |
| ExpenseDescription | Text | Description of the expense |
| ExpenseAmount | Number | Expense amount in INR |

Configure all four inputs as required.

For this lab, assume that submitted expenses contain valid, positive amounts and are eligible for reimbursement under the organization's expense policy.

## 8. Configure the Expense Amount Condition

Add a Condition node after the manual trigger.

**Node Name:** Check Expense Amount

Configure the following condition:

| Parameter | Value |
|---|---|
| Left Operand | ExpenseAmount |
| Operator | Is greater than |
| Right Operand | 5000 |

Ensure that 5000 is configured as a numeric value.

### True Branch

The expense exceeds INR 5,000 and requires manager approval.

### False Branch

The expense is INR 5,000 or below and is automatically approved.

## 9. Configure the Automatic Approval Branch

Inside the False branch, add an Outlook connector action.

**Connector:** Office 365 Outlook

**Action:** Send an email (V2)

### Email Configuration

| Parameter | Value |
|---|---|
| To | EmployeeEmail |
| Subject | Expense Request Automatically Approved |
| Importance | Normal |

### Email Body

```html
<h2 style="color:green;">Expense Approved</h2>

<p>Hello [EmployeeName],</p>

<p>Your expense request has been automatically
approved under the Nexora expense policy.</p>

<p><strong>Expense Description:</strong>
[ExpenseDescription]</p>

<p><strong>Expense Amount:</strong>
INR [ExpenseAmount]</p>

<p><strong>Status:</strong> Approved</p>

<p>Your expense falls within the automatic
approval threshold of INR 5,000.</p>

<p>Regards,<br>
Nexora Expense Management System</p>
```

Replace all placeholders with the corresponding dynamic content tokens from the manual trigger.

Use the HTML code view of the email body if available.

## 10. Add the Request for Information Node

Inside the True branch of the expense amount condition:

1. Select Add a step.
2. Search for Human review.
3. Select Request for information.
4. Configure the connection if prompted.

**Node Name:** Request Manager Approval

This node will request a decision from the designated manager before the workflow continues.

## 11. Configure the Human Review Request

Configure the following properties.

### Title

```text
Expense Approval Required - [EmployeeName]
```

### Message

```text
Hello,

An employee expense request requires your review.

Employee Name: [EmployeeName]

Expense Description: [ExpenseDescription]

Expense Amount: INR [ExpenseAmount]

The requested amount exceeds the automatic
approval threshold of INR 5,000.

Please review the expense and provide your
approval decision along with relevant comments.
```

Replace the placeholders with the corresponding dynamic content tokens.

### Assigned to

Enter the manager's organizational email address.

For demonstration purposes, enter your own Microsoft 365 email address.

## 12. Configure Human Review Inputs

Select Add an input in the Request for information node.

Configure the following two inputs:

| Input Name | Data Type | Required |
|---|---|---|
| ApproveExpense | Yes/No | Yes |
| ManagerComments | Text | Yes |

### Input 1: ApproveExpense

**Data Type:** Yes/No

**Input Name:** ApproveExpense

**Placeholder or Description:**

```text
Select Yes to approve the expense or No to reject it.
```

### Input 2: ManagerComments

**Data Type:** Text

**Input Name:** ManagerComments

**Placeholder or Description:**

```text
Provide the reason for approving or rejecting
the employee's expense request.
```

Use input names without spaces to avoid known issues when referencing response parameters in subsequent workflow actions.

## 13. Understand Human-in-the-Loop Execution

When the workflow reaches the Request for information node:

1. The workflow sends a review request to the manager through Outlook.
2. Workflow execution pauses.
3. The manager opens the request email.
4. The manager selects Yes or No.
5. The manager enters comments.
6. The manager submits the response.
7. Workflow execution resumes.
8. The submitted values become available to subsequent workflow actions.

The workflow does not need to continuously poll the manager's mailbox.

The Request for information node handles the waiting and response collection process.

### Example Human Response

```json
{
    "ApproveExpense": true,
    "ManagerComments": "The expense is justified for business travel."
}
```

This is an illustrative representation of the submitted values.

The actual response structure may contain additional connector metadata.

## 14. Configure the Manager Decision Condition

Add a Condition node immediately after the Request for information node.

Ensure that this condition remains inside the True branch of the original expense amount condition.

**Node Name:** Check Manager Decision

Configure the following condition:

| Parameter | Value |
|---|---|
| Left Operand | Request for information - ApproveExpense |
| Operator | Is equal to |
| Right Operand | true |

Use the Boolean value true rather than the text string "true".

### True Branch

The manager has approved the expense.

### False Branch

The manager has rejected the expense.

## 15. Configure the Manager Approval Branch

Inside the True branch of the manager decision condition, add an Outlook connector action.

**Connector:** Office 365 Outlook

**Action:** Send an email (V2)

### Email Configuration

| Parameter | Value |
|---|---|
| To | EmployeeEmail |
| Subject | Expense Request Approved by Manager |
| Importance | Normal |

### Email Body

```html
<h2 style="color:green;">Expense Approved</h2>

<p>Hello [EmployeeName],</p>

<p>Your expense request has been reviewed
and approved by your manager.</p>

<p><strong>Expense Description:</strong>
[ExpenseDescription]</p>

<p><strong>Expense Amount:</strong>
INR [ExpenseAmount]</p>

<p><strong>Status:</strong> Approved</p>

<p><strong>Manager Comments:</strong></p>

<p>[ManagerComments]</p>

<p>Your expense request can proceed to the
next stage of reimbursement processing.</p>

<p>Regards,<br>
Nexora Expense Management System</p>
```

### Dynamic Content Mapping

| Placeholder | Source |
|---|---|
| EmployeeName | Manual Trigger |
| EmployeeEmail | Manual Trigger |
| ExpenseDescription | Manual Trigger |
| ExpenseAmount | Manual Trigger |
| ManagerComments | Request for information |

## 16. Configure the Manager Rejection Branch

Inside the False branch of the manager decision condition, add an Outlook connector action.

**Connector:** Office 365 Outlook

**Action:** Send an email (V2)

### Email Configuration

| Parameter | Value |
|---|---|
| To | EmployeeEmail |
| Subject | Expense Request Rejected by Manager |
| Importance | Normal |

### Email Body

```html
<h2 style="color:#C62828;">Expense Rejected</h2>

<p>Hello [EmployeeName],</p>

<p>Your expense request has been reviewed
and rejected by your manager.</p>

<p><strong>Expense Description:</strong>
[ExpenseDescription]</p>

<p><strong>Expense Amount:</strong>
INR [ExpenseAmount]</p>

<p><strong>Status:</strong> Rejected</p>

<p><strong>Manager Comments:</strong></p>

<p>[ManagerComments]</p>

<p>Please review the comments and contact
your manager if further clarification
is required.</p>

<p>Regards,<br>
Nexora Expense Management System</p>
```

Replace all placeholders with the corresponding dynamic content tokens.

## 17. Final Workflow Structure

The completed workflow should resemble the following:

```text
Manual Trigger
    |
    v
Check Expense Amount
    |
    |-- False (Amount <= 5000)
    |     |
    |     v
    |     Outlook: Automatic Approval Email
    |
    |-- True (Amount > 5000)
          |
          v
          Request Manager Approval
          |
          v
          Check Manager Decision
          |
          |-- True
          |     |
          |     v
          |     Outlook: Approval Email
          |
          |-- False
                |
                v
                Outlook: Rejection Email
```

Save and publish the workflow.

## 18. Test Case 1: Automatic Approval

Initiate a manual workflow test.

### Workflow Inputs

| Input | Value |
|---|---|
| EmployeeName | Rahul Sharma |
| EmployeeEmail | Your organizational email |
| ExpenseDescription | Office stationery and supplies |
| ExpenseAmount | 2500 |

### Expected Behavior

- The expense amount condition evaluates to False.
- Manager approval is not required.
- The Request for information node is skipped.
- The employee receives an automatic approval email.
- The workflow completes without waiting for human input.

### Expected Result

```text
Expense Amount: INR 2,500
Approval Type: Automatic
Status: Approved
```

## 19. Test Case 2: Manager Approval

Initiate another manual workflow test.

### Workflow Inputs

| Input | Value |
|---|---|
| EmployeeName | Priya Mehta |
| EmployeeEmail | Your organizational email |
| ExpenseDescription | Hotel accommodation for client meeting |
| ExpenseAmount | 8500 |

### Expected Behavior

- The expense amount condition evaluates to True.
- The Request for information node sends a review request.
- The workflow pauses and waits for the manager.

### Manager Response

Open the review request in Outlook and provide:

| Input | Value |
|---|---|
| ApproveExpense | Yes |
| ManagerComments | Approved. The accommodation was required for an authorized client meeting. |

Select Submit.

### Expected Result

- The workflow resumes execution.
- The manager decision condition evaluates to True.
- The employee receives an approval email containing the manager's comments.

```text
Expense Amount: INR 8,500
Approval Type: Manager Review
Status: Approved
```

## 20. Test Case 3: Manager Rejection

Initiate another manual workflow test.

### Workflow Inputs

| Input | Value |
|---|---|
| EmployeeName | Amit Patel |
| EmployeeEmail | Your organizational email |
| ExpenseDescription | Purchase of premium office headphones |
| ExpenseAmount | 12000 |

### Manager Response

Open the review request in Outlook and provide:

| Input | Value |
|---|---|
| ApproveExpense | No |
| ManagerComments | The purchase was not authorized under the department's equipment budget. |

Select Submit.

### Expected Result

- The workflow resumes execution.
- The manager decision condition evaluates to False.
- The employee receives a rejection email containing the manager's comments.

```text
Expense Amount: INR 12,000
Approval Type: Manager Review
Status: Rejected
```

## 21. Test Case 4: Threshold Boundary

Test the workflow using an expense amount of exactly INR 5,000.

### Expected Result

The expense should be automatically approved because the condition checks whether the expense amount is strictly greater than INR 5,000.

Manager approval should not be requested.

## 22. Validate Workflow Execution History

Navigate to the workflow execution history.

Verify that:

- The workflow receives the employee expense details.
- The expense amount condition evaluates correctly.
- Low-value expenses bypass human review.
- High-value expenses trigger a human review request.
- The workflow waits for the manager's response.
- The workflow resumes after the response is submitted.
- Manager responses are available as dynamic content.
- The appropriate notification is sent.
- Only the applicable conditional branches execute.

## 23. Expected Test Results

| Test Case | Amount | Manager Decision | Final Status |
|---|---:|---|---|
| Office stationery | INR 2,500 | Not required | Approved |
| Hotel accommodation | INR 8,500 | Yes | Approved |
| Premium headphones | INR 12,000 | No | Rejected |
| Threshold boundary | INR 5,000 | Not required | Approved |

## 24. Understanding Human-in-the-Loop

Human-in-the-loop refers to an automation architecture in which human participation is incorporated at specific stages of workflow execution.

Rather than allowing automation to make every decision independently, the workflow can request human judgment when required.

### Common Enterprise Use Cases

- Financial expense approvals.
- Legal contract reviews.
- Insurance claim assessments.
- Procurement approvals.
- Security incident investigations.
- AI-generated content reviews.
- Compliance exception handling.

### Benefits

- Improved human oversight.
- Greater accountability.
- Reduced risk of inappropriate automated decisions.
- Support for organizational approval policies.
- Integration of human judgment with automated business processes.

## 25. Request for Information vs. Agent Human Assistance

| Capability | Request for Information | Agent Human Assistance |
|---|---|---|
| Configuration | Dedicated workflow node | Setting within an Agent node |
| Invocation | Explicit workflow step | When the agent determines assistance is needed |
| Human Input | Preconfigured structured fields | Assistance requested by the agent |
| Reviewer | Configured assignee | Agent connection owner |
| Example | Mandatory expense review | Clarification during an uncertain analysis |

Use Request for information when human review is explicitly required by business policy.

Use agent human assistance when an AI agent may need clarification or additional guidance while performing its task.

## 26. Important Considerations

- Human review requests must be assigned to users within the same tenant.
- The Request for information node sends review requests through Outlook.
- If multiple reviewers are assigned, the first submitted response is used.
- Assigning multiple reviewers does not implement unanimous approval.
- Workflow execution waits for the requested human response, subject to applicable execution limits.
- The INR 5,000 threshold is a fictional business rule used for demonstration.
- Production workflows should validate expense amounts and reimbursement eligibility.
- Production workflows should determine the authorized manager from a trusted organizational source.
- Production workflows should include audit logging and handling for unanswered requests.
- This workflow only records a decision through email notifications; it does not initiate reimbursement or transfer money.

## 27. Lab Summary

In this lab, we created an automated expense approval workflow incorporating human decision-making.

The workflow demonstrates:

- Manual workflow triggers.
- Numeric conditional branching.
- Native Request for information nodes.
- Structured human responses.
- Workflow suspension and resumption.
- Boolean response evaluation.
- Automated approval and rejection notifications.
- HTML email formatting.

The primary architectural lesson is to automate routine decisions using deterministic business rules while involving humans at predefined decision points.

## 28. Official Documentation

- [Request information from human review in workflows](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/flows-request-for-information)
- [Human-in-the-loop workflow guidance](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/workflows-human-in-the-loop)
- [Office 365 Outlook Connector](https://learn.microsoft.com/en-us/connectors/office365/)
