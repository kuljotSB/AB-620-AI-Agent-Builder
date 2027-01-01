# Lab: Building a Multi-Agent System with Connected Copilot Studio Agents

## 1. Lab Overview

In this lab, we will build a multi-agent system using Microsoft Copilot Studio.

We will create two independently managed agents and configure the primary agent to delegate specialized HR queries to the connected agent.

The lab demonstrates native agent-to-agent orchestration using the Microsoft Copilot harness.

## 2. Learning Objectives

- Understand multi-agent architectures.
- Create independently managed Copilot Studio agents.
- Configure connected agents.
- Understand intelligent task delegation.
- Configure agent descriptions for orchestration.
- Test and monitor agent-to-agent interactions.
- Understand the difference between connected agents and sub-agents.

## 3. Business Scenario

Nexora wants to provide employees with a centralized AI-powered workplace assistant.

The organization wants to separate general employee assistance from specialized HR policy management.

We will create two agents:

| Agent | Responsibility |
|---|---|
| Nexora Employee Assistant | Primary employee-facing agent and orchestration |
| Nexora HR Specialist | Specialized HR policy assistance |

The primary agent will automatically delegate HR-related requests to the HR Specialist.

## 4. Architecture

```mermaid
flowchart TD
    A[Employee] --> B[Nexora Employee Assistant]
    B --> C{HR Related Query?}
    C -->|Yes| D[Nexora HR Specialist]
    C -->|No| E[Generate Direct Response]
    D --> F[Return Specialist Response]
    F --> B
    E --> G[Employee Response]
    B --> G
```

The routing decision is performed by the agent's orchestration runtime rather than a manually configured If/Else condition.

## 5. Prerequisites

- Access to Microsoft Copilot Studio.
- Access to the Microsoft Copilot harness.
- Appropriate licensing and Copilot Credit capacity.
- Permission to create and publish agents.
- Both agents must reside in the same environment.

## 6. Create the HR Specialist Agent

Navigate to Microsoft Copilot Studio and create a new agent using the Microsoft Copilot harness.

**Agent Name:** Nexora HR Specialist

### Agent Description

```text
A specialized HR agent responsible for answering
employee questions about Nexora's leave policies,
employee benefits, remote working policies and
expense reimbursement policies.
```

### Agent Instructions

```text
You are the Nexora HR Specialist.

Your responsibility is to answer employee questions
about Nexora's internal HR policies.

Use the following fictional company policies as
the authoritative source of information.

LEAVE POLICY

- Employees receive 24 days of annual paid leave.
- Employees receive 12 days of sick leave annually.
- Annual leave exceeding 5 consecutive working days
  requires manager approval.
- Employees can carry forward a maximum of 5 unused
  annual leave days into the next calendar year.

REMOTE WORKING POLICY

- Employees can work remotely up to 2 days per week.
- Remote working arrangements require manager approval.
- Employees must remain available during core working
  hours from 10 AM to 4 PM.

EMPLOYEE BENEFITS

- Employees receive annual health insurance coverage
  of INR 500,000.
- Employees receive an annual learning and development
  allowance of INR 25,000.
- Employees receive an annual wellness allowance
  of INR 10,000.

EXPENSE REIMBURSEMENT POLICY

- Eligible business expenses up to INR 5,000
  can be automatically approved.
- Expenses exceeding INR 5,000 require manager approval.
- Expense claims must be submitted within 30 days.
- Employees must provide supporting receipts.

Follow these rules:

- Answer questions using only the policies provided.
- Do not invent additional HR policies.
- If information is unavailable, recommend contacting HR.
- Do not approve leave or expense requests.
- Do not claim to access employee-specific records.
- Provide concise and professional responses.
- When invoked by another agent, return the relevant
  HR policy information to the calling agent.
```

For simplicity, we will configure the fictional HR policies directly within the agent instructions.

No external knowledge sources, tools or connectors are required.

## 7. Test the HR Specialist Agent

Open the Preview tab and test the agent independently.

### Test Query 1

```text
How many days of annual paid leave do I receive?
```

**Expected Response:**

Employees receive 24 days of annual paid leave.

### Test Query 2

```text
Can I work remotely three days every week?
```

**Expected Response:**

Nexora allows employees to work remotely up to two days per week, subject to manager approval.

### Test Query 3

```text
What is my annual learning allowance?
```

**Expected Response:**

Employees receive an annual learning and development allowance of INR 25,000.

Verify that the agent answers questions using the configured policies.

## 8. Publish the HR Specialist Agent

Publish the Nexora HR Specialist agent.

Ensure that the agent is configured to allow connections from other agents.

If the relevant connection setting is exposed in the agent settings, enable it.

The specialist agent must be published before it can be added as a connected agent.

## 9. Create the Primary Agent

Create another agent using the Microsoft Copilot harness in the same environment.

**Agent Name:** Nexora Employee Assistant

### Agent Description

```text
A centralized workplace assistant that helps
Nexora employees with general workplace questions
and delegates specialized HR policy queries to
the Nexora HR Specialist agent.
```

### Agent Instructions

```text
You are the Nexora Employee Assistant.

You are the primary employee-facing assistant
for Nexora.

Your responsibilities are:

1. Respond to general workplace questions.
2. Understand employee requests.
3. Delegate specialized HR policy questions to
   the Nexora HR Specialist agent.
4. Present specialist responses clearly to employees.

AGENT DELEGATION RULES

Always delegate questions involving the following
topics to the Nexora HR Specialist:

- Annual leave.
- Sick leave.
- Leave carry-forward.
- Remote working policies.
- Employee benefits.
- Health insurance.
- Learning and development allowances.
- Wellness allowances.
- Expense reimbursement policies.

Do not answer Nexora-specific HR policy questions
using your own general knowledge.

Wait for the specialist agent's response before
providing the final answer.

Preserve all policy details, monetary amounts
and numerical values returned by the specialist.

For general workplace questions that do not
require HR policy information, respond directly.

Do not unnecessarily invoke the specialist agent.

Do not claim to perform actions such as approving
leave, submitting expenses or modifying employee
records.

If the specialist cannot answer a question,
communicate that limitation to the employee.

Maintain a professional and helpful tone.
```

Do not duplicate the HR policies in the primary agent's instructions.

This ensures that HR policy management remains centralized within the specialist agent.

## 10. Add the Connected Agent

Open the Nexora Employee Assistant agent.

1. Navigate to the Build tab.
2. Locate Connected agents in the components panel.
3. Open the Add a connected agent dialog.
4. Select the Nexora HR Specialist agent.
5. Review the agent's capabilities.
6. Configure its connection description.
7. Select Connect.

Verify that Nexora HR Specialist appears in the primary agent's components panel.

## 11. Configure the Connected Agent Description

The connected agent description helps the primary agent determine when to delegate requests.

Use the following description:

```text
Use this agent whenever an employee asks about
Nexora-specific HR policies, annual leave, sick
leave, leave carry-forward, remote working,
employee benefits, health insurance, learning
allowances, wellness allowances or expense
reimbursement rules.

This agent is the authoritative source for
Nexora HR policy information.

Do not invoke this agent for general workplace
productivity questions, greetings or unrelated
requests.
```

Save the configuration.

## 12. Understand Agent Orchestration

When an employee submits a request:

1. The primary agent evaluates the request.
2. The orchestration runtime determines whether
   specialist assistance is required.
3. HR-related requests are delegated to the
   connected HR Specialist.
4. The specialist processes the delegated task
   using its own instructions and configuration.
5. The specialist returns its response.
6. The primary agent presents the final response
   to the employee.

No manually configured workflow or conditional branching is required.

## 13. Test Case 1: HR Policy Delegation

Open the primary agent's Preview tab.

Submit the following query:

```text
How many annual paid leave days am I entitled to?
```

### Expected Behavior

- The primary agent identifies an HR-related query.
- The Nexora HR Specialist is invoked.
- The specialist retrieves the configured policy.
- The primary agent returns the specialist response.

### Expected Response

```text
Under Nexora's leave policy, employees receive
24 days of annual paid leave.
```

Inspect the available activity or execution trace to verify that the connected agent was invoked.

## 14. Test Case 2: Multiple HR Policies

Submit the following query:

```text
How many sick leave days do I get, and how much
can I spend on professional certifications annually?
```

### Expected Response

```text
Under Nexora's HR policies:

- Sick leave: 12 days annually.
- Learning and development allowance:
  INR 25,000 annually.

The learning allowance may be relevant to
professional certifications. Contact HR to
confirm specific certification eligibility.
```

The agent should not invent certification reimbursement rules that are not included in the policy.

## 15. Test Case 3: Expense Policy

Submit the following query:

```text
I have incurred a business expense of INR 8,500.
Does it require manager approval?
```

### Expected Response

```text
Yes. Under Nexora's expense reimbursement policy,
eligible expenses exceeding INR 5,000 require
manager approval.

You must submit the expense claim within 30 days
and provide supporting receipts.
```

The specialist provides policy guidance but does not actually approve the expense.

## 16. Test Case 4: General Workplace Query

Submit the following query:

```text
Give me three tips for conducting productive
team meetings.
```

### Expected Behavior

- The primary agent recognizes a general workplace query.
- The HR Specialist is not invoked.
- The primary agent generates a direct response.

### Expected Response

```text
1. Prepare and share a clear meeting agenda.
2. Assign time limits to discussion topics.
3. Document decisions and action items.
```

This test demonstrates selective agent delegation.

## 17. Test Case 5: Unsupported HR Policy

Submit the following query:

```text
What is Nexora's maternity leave policy?
```

### Expected Behavior

- The request is delegated to the HR Specialist.
- The specialist identifies that the policy is unavailable.
- The agent does not fabricate a response.

### Expected Response

```text
The available Nexora HR policies do not specify
maternity leave entitlements.

Please contact the HR department for the
applicable policy.
```

## 18. Test Case 6: Mixed-Domain Request

Submit the following query:

```text
How many days can I work remotely each week,
and give me three tips for staying productive
while working from home.
```

### Expected Behavior

- The primary agent delegates the remote working policy question.
- The specialist returns the company policy.
- The primary agent provides general productivity recommendations.
- The final response combines both results.

### Expected Response

```text
Nexora allows employees to work remotely up to
two days per week, subject to manager approval.

To stay productive while working remotely:

1. Establish a dedicated workspace.
2. Create a daily schedule.
3. Communicate regularly with your team.
```

This demonstrates how the primary agent can combine specialist knowledge with its own general capabilities.

## 19. Demonstrate Independent Agent Maintenance

Open the Nexora HR Specialist agent.

Modify the annual paid leave entitlement from 24 days to 28 days.

```text
Employees receive 28 days of annual paid leave.
```

Save and publish the HR Specialist agent.

Return to the primary agent and start a new test conversation.

Submit the following query:

```text
How many annual paid leave days do employees receive?
```

### Expected Response

```text
Employees receive 28 days of annual paid leave.
```

The primary agent's instructions do not need to contain the updated policy.

This demonstrates centralized knowledge management and independent agent maintenance.

If the previous policy is returned, verify that the specialist changes have been published and start a fresh test session.

## 20. Validate the Multi-Agent System

Verify the following:

- Both agents are independently configured.
- The HR Specialist is published.
- The primary agent has a connected agent.
- HR-related requests invoke the specialist.
- General workplace requests are handled directly.
- The specialist does not fabricate missing policies.
- Mixed-domain requests combine specialist and general information.
- Published policy updates are reflected in subsequent delegated responses.

Use the available execution trace to verify actual delegation rather than relying only on the final answer.

## 21. Connected Agents vs. Sub-Agents

| Capability | Connected Agent | Sub-Agent |
|---|---|---|
| Agent configuration | Independent | Part of the primary agent |
| Publishing | Independent | Published with the primary agent |
| Lifecycle management | Independent | Shared with primary agent |
| Reusability across primary agents | Supported | Primarily within its parent |
| Authentication and settings | Independently managed | Parent-scoped configuration |
| Example | Organization-wide HR specialist | Report formatting assistant |

Use connected agents when a specialized agent needs to be independently maintained, published or reused.

Use sub-agents when responsibilities need to be separated within a single agent solution.

## 22. Optional Enhancement: Add an IT Specialist

Create a third independent Copilot Studio agent.

**Agent Name:** Nexora IT Specialist

### Agent Description

```text
A specialized IT support agent responsible for
assisting employees with software issues,
hardware troubleshooting, account access and
general IT support questions.
```

Publish the agent and connect it to the Nexora Employee Assistant.

Update the primary agent's instructions to delegate IT-related questions to the IT Specialist.

### Updated Architecture

```mermaid
flowchart TD
    A[Employee] --> B[Nexora Employee Assistant]
    B --> C[Nexora HR Specialist]
    B --> D[Nexora IT Specialist]
    B --> E[Direct General Assistance]
```

This demonstrates how the architecture can be extended horizontally by connecting additional specialized agents.

## 23. Troubleshooting

| Issue | Recommended Solution |
|---|---|
| Specialist agent is not listed | Verify environment, harness, publication and sharing settings. |
| Primary agent does not invoke specialist | Improve the connected agent description and delegation instructions. |
| Specialist returns incorrect information | Test the specialist independently and review its instructions. |
| Old HR policies are returned | Publish specialist changes and start a fresh conversation. |
| Specialist is invoked unnecessarily | Narrow the connected agent description. |
| Connection fails | Verify agent ownership, permissions and availability for connections. |

## 24. Important Considerations

- Both agents must use the appropriate harness and reside in the same environment.
- Connected agents must be published and available for connections.
- Agent descriptions influence orchestration decisions.
- Delegation is AI-driven and should be tested using representative queries.
- Connected-agent delegation in the Microsoft Copilot harness supports one level of delegation.
- Review authentication and permissions before connecting agents with access to sensitive information.
- Agent-to-agent orchestration may introduce additional latency and consumption.
- The HR policies used in this lab are fictional.
- Production HR agents should use approved and maintained organizational knowledge sources.

## 25. Lab Summary

In this lab, we built a multi-agent system using two independent Copilot Studio agents.

The lab demonstrates:

- Primary agent configuration.
- Specialized agent configuration.
- Independent agent publishing.
- Native connected agents.
- Intelligent task delegation.
- Selective agent invocation.
- Agent reusability.
- Independent knowledge maintenance.
- Multi-agent orchestration testing.

The primary architectural lesson is to separate specialized responsibilities into independently managed agents while providing employees with a centralized conversational experience.

## 26. Official Documentation

- [Add a Copilot Studio agent as a connected agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-agent-connected)
- [Connected agents overview](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/authoring-add-other-agents)
- [Multi-agent orchestration patterns and best practices](https://learn.microsoft.com/en-us/microsoft-copilot-studio/guidance/multi-agent-patterns)
