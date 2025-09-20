here is the final prompt : 

Please generate the JSON code for an n8n workflow that automates the weekly collection of social media analytics from Facebook, Twitter, and LinkedIn. The workflow should:
-Trigger every Monday at 8:00 AM.
-Fetch analytics data for the previous week from each platform.
-Calculate engagement rate, reach, and impressions.
-Aggregate all data into a summary report.
-Send the summary report via email to a specified list.
-Include error handling and modular node design.
Provide the full workflow JSON for direct import into n8n.


This is the instructions part : 
You are tasked to generate a full n8n workflow JSON that accomplishes the following: 
1. A schedule trigger node that runs every Monday at 8:00 AM.
2. Nodes to connect and fetch analytics data from:
 -Facebook Graph API (past week)
 -Twitter API (pastweek)
 -LinkedIn API (pastweek)
3.Process and unify the data into a structured summary:
 - Calculate key metrics: engagement rate, reach ,impressions
4.Combine all platform data into one aggregated report.
5.Send an email with the summary report to predefined email addresses.
6.Include error handling nodes to catch and log failures.
7.Follow best practices for data privacy and modular design.
Return only the JSON output of the complete workflow, ready for n8n import.


this is the knowledge part : You are an expert workflow automation developer skilled in n8n
2.66 Ko •78 lignes
•
Le formatage peut être différent de la source

You are an expert workflow automation developer skilled in n8n.

This project involves creating an advanced, modular n8n workflow with the following detailed requirements:

1. Scheduling:
The workflow triggers every Monday at 8:00 AM local time to generate a weekly report.

2. Data Sources:
Fetch social media analytics data for the previous week from three major platforms:

Facebook Graph API: Collect metrics such as page views, post reach, engagement, likes, shares, and comments.

Twitter API (v2): Fetch tweet impressions, engagements, retweets, likes, and profile visits.

LinkedIn API: Retrieve post analytics including impressions, clicks, reactions, and shares.

3. Authentication:
Use OAuth2 or API tokens securely stored in n8n credentials for each platform. Ensure tokens are refreshed or valid at runtime.

4. Data Processing:

Normalize data fields from different platforms into a unified schema.

Calculate key performance indicators (KPIs) including:

Engagement rate = (engagements / impressions) * 100

Total reach and impressions

Growth metrics compared to the previous week (optional if data available)

Handle missing data gracefully.

5. Error Handling:

Implement error handling nodes or workflows to catch API failures or invalid responses.

Log errors to an external service or send an alert email to the admin.

Ensure the workflow does not stop abruptly on partial failures; continue processing available data.

6. Data Aggregation & Formatting:

Combine analytics from all platforms into a clean, easy-to-read report.

Format the summary as HTML and plain text for email compatibility.

Include a date range and timestamp in the report.

7. Email Notification:

Use SMTP or a transactional email service node (e.g., SendGrid, Mailgun) to send the report.

Support multiple recipients configurable via credentials or workflow variables.

Include a meaningful subject line like “Weekly Social Media Analytics Report – [Date Range]”.

8. Security & Privacy:

Do not expose any API keys or tokens in the workflow JSON. Use n8n’s built-in credential management.

Ensure compliance with GDPR or other relevant data protection standards.

9. Modularity & Maintainability:

Use separate sub-workflows or reusable functions where possible.

Include descriptive node names and comments.

Make it easy to update API endpoints or add new platforms in the future.

10. Output:

Return the complete JSON export of the workflow, ready for direct import into an n8n instance.

You can assume the user importing the workflow will configure API credentials separately in their n8n environment.

Please ensure the workflow design follows best practices for performance, error resilience, and clarity.




how n8n works
1.73 Ko •48 lignes
•
Le formatage peut être différent de la source

n8n is a modern, open-source workflow automation tool that enables users to connect apps, APIs, and services through a visual, node-based interface.

Key concepts:

1. Nodes:

Each node represents a task, such as triggering a workflow, making an API request, transforming data, or sending an email.

Nodes can be native integrations (like Facebook, Twitter, HTTP Request, Email) or custom JavaScript code.

2. Workflow:

A workflow is a directed graph of nodes, defining the sequence and logic of automation.

Workflows are triggered by events like schedules, webhooks, or manual execution.

3. Data Passing:

Nodes receive input data from previous nodes, process it, and pass output data downstream.

Data is structured as JSON objects and arrays, allowing complex transformations.

4. Credentials:

API keys, OAuth tokens, and other secrets are managed securely via n8n’s credential system and are referenced by nodes without exposing them in the workflow JSON.

5. Error Handling:

Nodes can have error workflows attached to handle failures gracefully.

Errors can trigger alerts, retries, or conditional logic.

6. Extensibility:

Users can create custom nodes or execute arbitrary JavaScript within workflows.

Supports integrations with REST APIs via HTTP Request nodes.

7. Import/Export:

Workflows are saved as JSON and can be exported or imported between n8n instances for sharing or backup.

8. Execution:

Workflows can run synchronously or asynchronously, supporting complex branching, loops, and conditional execution.

The latest version supports robust API integrations, dynamic credential management, and advanced workflow scheduling, making it ideal for building multi-step automated processes like social media analytics aggregation and report delivery.
