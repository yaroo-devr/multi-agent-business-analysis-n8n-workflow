# Multi-Agent n8n Workflows

This project contains a set of n8n workflows designed to automate prompt-driven analysis and reporting for the Saudi client. The workflows work together as a multi-agent system to deliver actionable insights and presentations.

## Features

- **Prompt-Driven Analysis**: Accepts a user prompt and initiates a workflow sequence.
- **Web Analysis**: Agents search and analyze relevant information from the web based on the prompt.
- **Knowledge Base Alignment**: Integrates and aligns findings with internal knowledge bases (e.g., Office, SWOT analysis).
- **SWOT Analysis Generation**: Automatically produces a SWOT analysis report tailored to the prompt and context.
- **Google Slides Generation**: Creates Google Slides presentations summarizing the findings and analysis.

## Workflow Files

- `Contextual_Retrieval (2).json`: Retrieves contextual information from web and knowledge bases.
- `Functional_Main_Agent (1).json`: Orchestrates the main workflow logic and agent coordination.
- `Google_Search_Agent (1).json`: Performs targeted Google searches for prompt-related topics.
- `Problem_And_Solution_DiscoveryAgent (1).json`: Identifies problems and solutions from gathered data.
- `slides_Agent (1).json`: Generates Google Slides presentations.
- `Updating_Office_KnowledgeBase.json`: Updates and maintains the office knowledge base.
- `Updating_Swot_analysis_KnowledgeBase.json`: Updates and maintains the SWOT analysis knowledge base.

## Usage

1. Import the JSON workflow files into your n8n instance.
2. Trigger the main agent with a prompt describing your analysis needs.
3. The system will:
   - Search the web for relevant information
   - Align findings with your internal knowledge bases
   - Generate a SWOT analysis
   - Create a Google Slides presentation
4. Review and use the generated outputs for decision-making and presentations.

## Requirements

- n8n installed and running
- Access to Google Slides API (for slide generation)
- Configured knowledge bases (Office, SWOT)

## Customization

You can modify the workflows to:

- Add new agents for different analysis types
- Integrate additional knowledge bases
- Change output formats (e.g., PDF, Excel)

## License

This project is intended for internal use by the Saudi client. Please contact the project owner for permissions or contributions.
