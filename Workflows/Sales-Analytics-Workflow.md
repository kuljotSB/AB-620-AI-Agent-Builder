# Lab 2: Automated Sales Analytics Using Python

## 1. Lab Overview

In this lab, we will build an automated sales analytics workflow using the Microsoft Copilot harness in Microsoft Copilot Studio.

The workflow will use the native Python Code node to calculate sales performance metrics, an inline AI agent to interpret the results, and the Outlook connector to send a sales performance report.

## 2. Learning Objectives

- Configure the native Python Code node.
- Pass workflow inputs to Python.
- Process JSON data using Python.
- Perform deterministic business calculations.
- Configure structured Python outputs.
- Pass Python outputs to an inline agent.
- Generate AI-powered business insights.
- Send automated reports using Outlook.

## 3. Business Scenario

Nexora sells electronic products and wants to automate its sales performance reporting process.

The organization wants to calculate:

- Total revenue.
- Total cost.
- Gross profit.
- Gross profit margin.
- Total units sold.
- Best-selling product by revenue.

An AI agent will interpret these calculated metrics and generate a concise business performance report.

## 4. Workflow Architecture

```mermaid
flowchart TD
    A[Manual Trigger] --> B[Python Code Node]
    B --> C[Sales Analytics Agent]
    C --> D[Outlook - Send Email]
```

## 5. Prerequisites

- Access to Microsoft Copilot Studio.
- Access to the Microsoft Copilot harness.
- Availability of the Python Code node.
- Access to Office 365 Outlook.
- Appropriate licensing and connector permissions.

## 6. Create the Workflow

Navigate to Microsoft Copilot Studio and create a new workflow.

**Workflow Name:** Automated Sales Performance Analyzer

**Workflow Description:**

Analyzes sales transaction data using Python, calculates key performance metrics, generates AI-powered business insights and sends an automated sales performance report.

## 7. Configure the Workflow Trigger

Configure a manual trigger with the following inputs:

| Input Name | Data Type | Description |
|---|---|---|
| ReportingPeriod | Text | Reporting period for the sales analysis |
| SalesData | Text | Sales data in JSON format |

## 8. Prepare Sample Sales Data

Use the following JSON dataset for testing:

```json
[
    {
        "product": "Laptop",
        "units": 100,
        "unitPrice": 750,
        "unitCost": 550
    },
    {
        "product": "Monitor",
        "units": 80,
        "unitPrice": 250,
        "unitCost": 180
    },
    {
        "product": "Keyboard",
        "units": 150,
        "unitPrice": 50,
        "unitCost": 30
    },
    {
        "product": "Headphones",
        "units": 100,
        "unitPrice": 100,
        "unitCost": 95
    }
]
```

### Dataset Description

| Field | Description |
|---|---|
| product | Product name |
| units | Number of units sold |
| unitPrice | Selling price per unit |
| unitCost | Cost per unit |

All monetary values are denominated in USD.

## 9. Add the Python Code Node

Add a Code node after the manual trigger.

**Node Name:** Calculate Sales Metrics

1. Select Code (preview).
2. Configure the connection if prompted.
3. Navigate to the Configure tab.
4. Select Write code yourself.

## 10. Configure Python Inputs

Add the following input to the Code node:

| Input Name | Dynamic Value |
|---|---|
| sales_data | Trigger - SalesData |

The input name must match the name referenced in the Python code.

## 11. Configure Python Code

Paste the following Python script into the Code node:

```python
import json

def main(inputs):

    # Read sales data
    sales = json.loads(inputs["sales_data"])

    total_revenue = 0
    total_cost = 0
    total_units = 0
    product_revenue = {}

    # Calculate sales metrics
    for item in sales:

        revenue = item["units"] * item["unitPrice"]
        cost = item["units"] * item["unitCost"]

        total_revenue += revenue
        total_cost += cost
        total_units += item["units"]

        product = item["product"]

        product_revenue[product] = (
            product_revenue.get(product, 0) + revenue
        )

    # Calculate profit and margin
    gross_profit = total_revenue - total_cost

    profit_margin = (
        gross_profit / total_revenue * 100
        if total_revenue > 0 else 0
    )

    # Identify best-selling product
    best_product = max(
        product_revenue,
        key=product_revenue.get,
        default="None"
    )

    # Return workflow outputs
    return {
        "totalRevenue": total_revenue,
        "totalCost": total_cost,
        "grossProfit": gross_profit,
        "profitMargin": round(profit_margin, 2),
        "totalUnitsSold": total_units,
        "bestProduct": best_product
    }
```

## 12. Understand the Python Code

### Read Workflow Input

The inputs dictionary contains the values passed to the Python Code node.

```python
inputs["sales_data"]
```

The json.loads() function converts the JSON string into a Python list.

### Calculate Revenue

```python
revenue = item["units"] * item["unitPrice"]
```

Revenue represents the total income generated from product sales.

### Calculate Cost

```python
cost = item["units"] * item["unitCost"]
```

Cost represents the direct cost associated with the products sold.

### Calculate Gross Profit

```python
gross_profit = total_revenue - total_cost
```

### Calculate Gross Profit Margin

```python
profit_margin = gross_profit / total_revenue * 100
```

### Identify Best-Selling Product

```python
best_product = max(
    product_revenue,
    key=product_revenue.get
)
```

The product with the highest aggregated revenue is identified as the best-selling product.

### Return Structured Outputs

The main() function returns a dictionary containing the calculated metrics.

These values can be referenced by subsequent workflow nodes.

## 13. Configure Python Structured Output

Navigate to the Output configuration of the Code node.

Configure the following output properties:

| Property Name | Data Type |
|---|---|
| totalRevenue | Number |
| totalCost | Number |
| grossProfit | Number |
| profitMargin | Number |
| totalUnitsSold | Integer |
| bestProduct | String |

Alternatively, select Custom JSON and provide the following schema:

```json
{
    "type": "object",
    "properties": {
        "totalRevenue": {
            "type": "number"
        },
        "totalCost": {
            "type": "number"
        },
        "grossProfit": {
            "type": "number"
        },
        "profitMargin": {
            "type": "number"
        },
        "totalUnitsSold": {
            "type": "integer"
        },
        "bestProduct": {
            "type": "string"
        }
    },
    "required": [
        "totalRevenue",
        "totalCost",
        "grossProfit",
        "profitMargin",
        "totalUnitsSold",
        "bestProduct"
    ]
}
```

## 14. Test the Python Code Node

Navigate to the Run node tab.

Provide the sample JSON dataset as the sales_data input.

Execute the Python code.

### Expected Output

```json
{
    "totalRevenue": 112500,
    "totalCost": 83400,
    "grossProfit": 29100,
    "profitMargin": 25.87,
    "totalUnitsSold": 430,
    "bestProduct": "Laptop"
}
```

Verify that the Python Code node successfully returns the calculated sales metrics.

## 15. Configure the Inline Agent

Add an Agent node after the Python Code node.

**Agent Name:** Sales Performance Analyst

**Agent Description:**

Analyzes calculated sales performance metrics and generates concise business insights and recommendations.

### Agent Instructions

```text
You are a Sales Performance Analyst working
for Nexora.

Analyze the supplied sales performance metrics
and generate a professional business report.

Your report should include:

1. An executive summary of sales performance.
2. Insights into overall profitability.
3. Information about the best-selling product.
4. Three practical business recommendations.

Follow these rules:

- Use only the supplied sales metrics.
- Do not recalculate numerical values.
- Do not fabricate additional information.
- Do not invent historical sales trends.
- Keep the report concise and professional.

Return the report as valid HTML suitable for rendering
in Microsoft Outlook emails.

Formatting requirements:

- Use <h2> for the report title.
- Use <h3> for section headings.
- Use <p> for paragraphs.
- Use <strong> for important metrics.
- Use <ul> and <li> for bullet points.
- Use <table>, <tr>, <th> and <td> for tabular data.
- Use inline CSS for styling.
- Do not use Markdown formatting.
- Do not wrap the HTML in code fences.
- Do not include JavaScript or external stylesheets.
- Return only the raw HTML content.
```

### Agent Message

Configure the following message using dynamic content from the workflow trigger and Python Code node:

```text
Analyze the following sales performance metrics.

Reporting Period:
[ReportingPeriod]

Total Revenue:
[totalRevenue]

Total Cost:
[totalCost]

Gross Profit:
[grossProfit]

Gross Profit Margin:
[profitMargin]%

Total Units Sold:
[totalUnitsSold]

Best-Selling Product:
[bestProduct]

Generate a concise sales performance report.
```

Replace all placeholders with the corresponding dynamic content tokens.

### Knowledge and Tools

No additional knowledge sources or tools are required.

### Agent Output

Configure the agent to return a text response.

A custom JSON schema is not required for the agent in this lab.

## 16. Configure the Outlook Connector

Add a connector action after the inline Agent node.

**Connector:** Office 365 Outlook

**Action:** Send an email (V2)

### Email Configuration

| Parameter | Value |
|---|---|
| To | Your organizational email address |
| Subject | Sales Performance Report - [ReportingPeriod] |
| Importance | Normal |

### Email Body

```text
Hello Sales Management Team,

The automated sales analytics workflow has
completed its analysis.

Reporting Period: [ReportingPeriod]

SALES PERFORMANCE METRICS

Total Revenue: $[totalRevenue]

Total Cost: $[totalCost]

Gross Profit: $[grossProfit]

Gross Profit Margin: [profitMargin]%

Total Units Sold: [totalUnitsSold]

Best-Selling Product: [bestProduct]


AI-GENERATED BUSINESS ANALYSIS

[Agent Response]


Regards,
Nexora Sales Analytics System
```

Map the numerical metrics directly from the Python Code node.

Map the AI-generated business analysis from the Agent node.

## 17. Test the Complete Workflow

Save the workflow and initiate a manual test.

### Input 1: ReportingPeriod

```text
December 2026
```

### Input 2: SalesData

```json
[
    {
        "product": "Laptop",
        "units": 100,
        "unitPrice": 750,
        "unitCost": 550
    },
    {
        "product": "Monitor",
        "units": 80,
        "unitPrice": 250,
        "unitCost": 180
    },
    {
        "product": "Keyboard",
        "units": 150,
        "unitPrice": 50,
        "unitCost": 30
    },
    {
        "product": "Headphones",
        "units": 100,
        "unitPrice": 100,
        "unitCost": 95
    }
]
```

### Expected Results

| Metric | Value |
|---|---:|
| Total Revenue | $112,500 |
| Total Cost | $83,400 |
| Gross Profit | $29,100 |
| Gross Profit Margin | 25.87% |
| Total Units Sold | 430 |
| Best-Selling Product | Laptop |

### Sample AI-Generated Analysis

The organization generated total revenue of $112,500 during the reporting period, resulting in a gross profit of $29,100 and an overall gross profit margin of 25.87%.

Laptop was the highest revenue-generating product.

Recommended actions:

- Maintain adequate inventory for the highest revenue-generating product.
- Review product-level profitability to identify opportunities for cost optimization.
- Monitor sales performance regularly to support future business decisions.

The actual AI-generated analysis may vary.

## 18. Test with a Different Dataset

Execute the workflow again using the following sales data:

```json
[
    {
        "product": "Tablet",
        "units": 50,
        "unitPrice": 400,
        "unitCost": 250
    },
    {
        "product": "Smartwatch",
        "units": 100,
        "unitPrice": 200,
        "unitCost": 120
    },
    {
        "product": "Smartphone",
        "units": 80,
        "unitPrice": 600,
        "unitCost": 450
    }
]
```

### Expected Results

| Metric | Value |
|---|---:|
| Total Revenue | $88,000 |
| Total Cost | $60,500 |
| Gross Profit | $27,500 |
| Gross Profit Margin | 31.25% |
| Total Units Sold | 230 |
| Best-Selling Product | Smartphone |

This demonstrates that the same Python code can process different datasets without requiring modifications.

## 19. Validate Workflow Execution

Navigate to the workflow execution history.

Verify that:

- The manual trigger receives the input values.
- The Python Code node successfully processes the JSON data.
- The calculated metrics are returned as structured outputs.
- The inline agent receives the calculated metrics.
- The inline agent generates a business performance report.
- The Outlook connector successfully sends the email.

## 20. Python Code Node vs. Agent Node

| Capability | Python Code Node | Agent Node |
|---|---|---|
| Mathematical calculations | Deterministic | AI-generated |
| Data processing | Programmatic | Instruction-based |
| Business logic | Explicit code | AI reasoning |
| Natural language understanding | Limited without additional logic | Supported |
| Business interpretation | Requires programmed logic | Supported |
| Output consistency | Consistent for identical inputs | May vary |

Use the Python Code node for precise calculations and deterministic business logic.

Use the Agent node for contextual understanding, summarization and business recommendations.

## 21. Lab Summary

In this lab, we built a sales analytics workflow combining Python-based calculations with AI-powered business analysis.

The workflow demonstrates:

- Native Python Code nodes.
- Python input configuration.
- JSON data processing.
- Mathematical calculations.
- Structured Python outputs.
- Inline AI agents.
- Dynamic content mapping.
- Outlook connector integration.

The primary architectural lesson is to use Python for deterministic calculations and AI agents for interpreting the calculated results.

## 22. Official Documentation

- [Configure the Code Node](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/code-node-workflow)
- [Configure the Agent Node](https://learn.microsoft.com/en-us/microsoft-copilot-studio/workflows-experience/agent-node-workflow)
- [Office 365 Outlook Connector](https://learn.microsoft.com/en-us/connectors/office365/)

## 23. Important Considerations

- The Python Code node is a preview feature.
- The dataset and organization used in this lab are fictional.
- The Python script assumes valid JSON input containing the required fields.
- Production implementations should include additional input validation and error handling.
- AI-generated recommendations should be reviewed before implementation.
- Feature availability and designer labels may vary across environments.
- Test the complete workflow in the target tenant.
