For years, building a Power BI report has meant dragging fields onto a canvas, nudging visuals into place, and clicking through formatting panes one property at a time. That workflow has produced some genuinely great dashboards and visuals. Now there's a new way to fast-track report development, taking the same craft and moving it to the next level by leveraging an agent.

The [Power BI Desktop Bridge](https://learn.microsoft.com/en-us/power-bi/developer/agentic/power-bi-desktop-bridge-overview) enables external tools to communicate with a running instance of Power BI Desktop through the APIs it exposes. Using the bridge, agents and external tools can interact directly with Power BI Desktop to reload changes without restarting the app, take screenshots for validation, and more.

<img width="878" height="655" alt="image" src="https://github.com/user-attachments/assets/75589431-bbe1-4a75-abad-e664da332b60" />

_Power BI Bridge in Preview as of September 2026_
<br><br>

A great example of how to leverage the bridge is the [Report Authoring Skill](https://learn.microsoft.com/en-us/power-bi/developer/agentic/power-bi-report-authoring-skill-overview), which uses the bridge to read report definitions, apply changes, and verify results in an iterative edit-and-verify workflow.

The Power BI Report Authoring skill points at something different. Because a PBIP project is just a folder of files rather than a sealed binary, a report stops being something only a human can build by hand, and it becomes something a developer can describe and hand to an agent to lay out, while staying focused themselves on the model, the data, and whether the report actually answers the business questions.

This shift is why the semantic model matters so much here too. To let an agent work properly on a thin report, you clone the semantic model's repository locally and add it to the project folder alongside the report, so the agent can see the model's structure directly instead of guessing at it 
(more on exactly how below).

For BI developers, that's a powerful evolution. It doesn't replace the craft of report design, but it frees up time to focus on the insights and data model development.

I've been testing this skill to see how far it's actually come. Here's what it is, how I set it up, and what happened when I pointed it at a real report.

# What the Power BI Report Authoring skill is

The Power BI Report Authoring skill (`powerbi-report-authoring`) is a Microsoft agent skill that lets an AI agent author, modify, and validate Power BI report definitions using natural language. It works against the PBIR (Power BI Report) format, which is what powers PBIP (Power BI Project) files.

It's distributed as part of the [Power BI authoring plugin](https://github.com/microsoft/skills-for-fabric/tree/main/plugins/powerbi-authoring), inside [Skills for Fabric](https://github.com/microsoft/skills-for-fabric) (Microsoft's first-party marketplace of agent skills for Fabric). It's optimised for GitHub Copilot CLI, but it is compatible with other agentic CLI tools such as Claude Code, Codex, and Windsurf.

On its own, the Power BI Report Authoring skill focuses only on the report layer. The broader Power BI agent ecosystem adds the other capabilities needed for an end-to-end workflow:

* **Report Authoring skill**: creates and modifies report definitions (pages, visuals, formatting, filters, etc.).
* **Report Design skill**: produces a design brief that feeds into report creation.
* **Report Planner skill**: orchestrates requirements gathering, planning, and report generation.
* **Desktop Bridge**: provides the connection to a running Power BI Desktop instance for reloads, screenshots, and validation.
* **Modeling MCP Server**: exposes semantic model metadata and modeling operations.

Together, these components enable an agentic workflow that can understand the semantic model, plan a report, generate layouts, build visuals, validate the output in Power BI Desktop, and prepare the solution for deployment.

This is also a different experience from the Copilot feature built directly into Power BI Desktop. Rather than operating only within the application, these agentic tools can work across the report definition, semantic model, project files, and supporting Power BI tooling as part of a broader development workflow.

# PBIP and PBIR are the reason any of this works
Save a report as a PBIP file instead of a `.pbix`, and Power BI Desktop breaks it apart into plain files: pages, visuals, filters, and formatting all become PBIR JSON files on disk.
That's the whole trick. A `.pbix` is a sealed binary, so there's nothing for an agent to read or safely edit. A PBIP project is just a folder of text files, so an agent can open it, understand it, and change it the same way it would edit code. Without that format change, none of this natural-language design stuff would be possible.

## Before you let an agent touch your report
Three things are worth knowing up front:
* PBIP only, not `.pbix`. The skill only works with PBIP files.
* Commit a baseline first. Do this before letting the agent modify anything, the same way you would before a risky refactor, you want an easy way back if it makes a mess.
* The PBIR file is the source of truth. If you've made changes in Power BI Desktop but haven't saved them, the agent will read whatever was last saved and won't know your unsaved edits exist.


# Install GitHub Copilot CLI

* Install GitHub Copilot CLI, which is the agent actually running the skill. This is a one-off setup. On Windows you can grab it from the Microsoft Store, or install it via powershell. Refer to https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli
<br><br>

```sql
winget install GitHub.Copilot
```
<br><br>
<img width="904" height="451" alt="image" src="https://github.com/user-attachments/assets/8f41fb11-b46a-47a1-bee2-e57590763df2" />
<br><br>
<img width="940" height="470" alt="image" src="https://github.com/user-attachments/assets/95a9f407-d338-43ca-bad7-76afeae9e9ba" />
<br><br>

Now that GitHub Copilot CLI is installed, it's time to run it. Unlike a traditional desktop application, GitHub Copilot CLI runs directly inside a terminal such as PowerShell rather than opening its own window. Open PowerShell, run the command copilot, and then sign in when prompted.
<br><br>

<img width="934" height="213" alt="image" src="https://github.com/user-attachments/assets/651a9c87-bdbe-4bf3-84fd-5d4e602a5a17" />

<img width="940" height="774" alt="image" src="https://github.com/user-attachments/assets/3cb43f52-4b0d-4903-80a8-48ef4ad5c673" />
<br><br>

The next step is to install the Skills for Fabric marketplace so GitHub Copilot has access to the Power BI and Fabric skills we'll be using. Navigate to the [Skills for Fabric GitHub repository](https://github.com/microsoft/skills-for-fabric/tree/main) and copy the installation command shown in the setup instructions. Then paste it into your Copilot CLI session to register the marketplace.

<br><br>
<img width="940" height="412" alt="image" src="https://github.com/user-attachments/assets/bfe7784f-fd2b-4ba6-a52a-34fb753c40d1" />

```sql
/plugin marketplace add microsoft/skills-for-fabric
```

Past it in into the terminal and run
<br><br>
<img width="940" height="522" alt="image" src="https://github.com/user-attachments/assets/b7dcb614-43bc-42f5-9f5f-38ee72bfd34d" />
<br><br>
<img width="940" height="210" alt="image" src="https://github.com/user-attachments/assets/4fefbad7-84b9-4761-8ecd-6e7d8b3dc99c" />
<br><br>

This have added the Microsoft/skills-for-fabric marketplace; it does not necessarily install or activate every skill from it. The Fabric marketplace was registered successfully, but none of its plugins/skills have been installed yet.
Copy this plugin json file https://github.com/microsoft/skills-for-fabric/blob/main/plugins/powerbi-authoring/.github/plugin/plugin.json and ask Guthub copilot to do the installation of  powerbi-authoring
<br><br>
<img width="940" height="504" alt="image" src="https://github.com/user-attachments/assets/5ecc5bcc-e6eb-41b5-8508-8595d5f7c2f3" />
<br><br>
<img width="940" height="508" alt="image" src="https://github.com/user-attachments/assets/2f15b83e-197d-4b73-88c4-d920ab3870ef" />
<br><br>

This plugin will install the 5 skills below:
•  `semantic-model-authoring`  
•  `powerbi-report-planning`  
•  `powerbi-report-design`  
•  `powerbi-report-authoring`  
•  `powerbi-report-management`  

Re start copilot completely `/exit` and start a fresh session `copilot`. Then `/env` and check all skills installed
<br><br>
<img width="940" height="502" alt="image" src="https://github.com/user-attachments/assets/7bb4d824-51ed-4b96-a64e-1b59a916d68c" />

Fabric Power BI skills are now available and GitHub Copilot agent can use them.

# Testing Power BI Report Authoring Skill with GitHub Copilot Agent
## Create a PBIP File and Prepare Your Environment

### Step 1: Create a New Power BI Report
* Open Power BI Desktop.
* Create a new empty report.
* Connect the report to your existing semantic model in Fabric
* Once the semantic model has loaded successfully, save the report as a Power BI Project (.pbip) file.

_In this demo, we will use a thin report, where the semantic model is stored as a separate data asset and is not embedded within the report itself._

<img width="940" height="503" alt="image" src="https://github.com/user-attachments/assets/db0826e1-410a-4404-8317-e7d03accedb0" />

### Step 2: Open a Command Line Interface
To use the Power BI Report Skills, you will need to work from a command line interface (CLI). In this tutorial, we will use PowerShell.

* Open PowerShell.
* Change the directory to the folder where the PBIP file is saved using the `cd` command.
* Verify using `dir *.pbip`
* Once your PowerShell session is pointing to the PBIP project directory, you are ready to install and use the Power BI Report Skills by entering `copilot`
<br><br>

<img width="940" height="468" alt="image" src="https://github.com/user-attachments/assets/45aa3d05-142e-452e-8207-340433475785" />
<br><br>

When prompted to trust files in the selected folder, click `Yes`. Once trusted, the PBIP project folder becomes the active working directory, enabling the Power BI skills to access and analyse the project files.

> Tip: Keep Power BI Desktop and the Copilot CLI visible side by side. This makes it easier to track UI updates in Power BI and interact with Copilot at the same time.
<br><br>

Once you have navigated to the PBIP project folder, verify that Copilot can access the project files by asking `List all PBIP files in the current directory`. Copilot should return the PBIP files found in the current folder, confirming that the project is correctly configured and accessible.

<br><br>

<img width="940" height="526" alt="image" src="https://github.com/user-attachments/assets/a0d419af-749d-4054-bcbb-234961afc001" />

<br><br>

### Adding Semantic Model Details

To get started, I prompted `Analyze the report definition in this PBIP and propose a modern executive dashboard design`. The below was the initial result. Because this was a thin report, the outcome highlighted an important limitation. The report definition contained no information about the underlying semantic model, which turned out to be critical for generating working visuals.
While the Authoring Skill was able to propose a dashboard layout, many of the generated visuals contained broken field bindings. This happened because the skill could not access or discover the structure of the semantic model that was hosted separately in Fabric.
<br><br>

<img width="940" height="531" alt="image" src="https://github.com/user-attachments/assets/6d69dcca-0699-48da-b86f-4b0d7db5d39b" />

<br><br>

**Key takeaway**: The Authoring Skill works best when the PBIP project includes both the report and semantic model definitions. With access to the model structure, it can reliably create and modify data-bound visuals.

When working with thin reports, where the semantic model is hosted separately in Fabric, the skill may generate visuals with broken field bindings because it cannot automatically discover the model metadata.

**Recommendation**: When designing or modifying thin reports, clone the latest version of the semantic model repository alongside the PBIP project. This provides the context needed to generate accurate visual configurations and maintain valid field bindings.

<br><br>
<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/d7908c7b-3e93-4f64-a1c5-6e416eee241c" />
<br><br>

<img width="680" height="300" alt="image" src="https://github.com/user-attachments/assets/19e9e8fb-9798-48fd-ad72-dc73926cf633" />
<br><br>

After adding the semantic model definition to the project folder, Copilot was able to understand the model's structure, even though it remained a separate Fabric asset from the thin report. This additional context enabled the Authoring Skill to generate and modify visuals more reliably.
<br><br>

<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/b58b5365-ecaf-49fe-8100-7a1435178c04" />

<img width="899" height="766" alt="image" src="https://github.com/user-attachments/assets/8c8fb8c2-eaac-4756-889a-f034a0376703" />
<br><br>

### Getting it to look good
Once the report structure was working, the next challenge was improving the visual design. The simplest way to do this was to provide the agent with a design reference. I added a design asset to the project folder and then prompted:

`Improve the UI design by making it look similar to the design-inspiration file in the project folder.`

While I used a .gif as a visual reference, a Power BI template (.pbit) is often even more effective because it provides both aesthetic guidance and report design metadata. This gives the agent a much richer understanding of the desired layout, formatting, and visual style.

Think of it as handing a designer a finished mock-up rather than describing the design in words. The more concrete the reference material, the better the results. In this exercise, providing a visual inspiration file significantly improved the quality and consistency of the generated report design (refer to image below).
<br><br>
<img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/3e1c86de-5bf7-411f-a863-0086de777c9e" />
<br><br>

# Conclusion
By storing Power BI projects as a collection of plain-text files, PBIP makes report definitions accessible to AI agents in a way that traditional .pbix could not. To get the best results, it helps to treat a PBIP project like source code. Commit a clean baseline before each agent session, save your changes in Power BI Desktop before prompting the agent, and work from version-controlled files whenever possible. These simple practices make it easy to review, revert, and experiment without risking hours of manual rework.

One of the key lessons from this exercise is that context matters. The agent's first pass was useful for generating structure, but the quality improved significantly as additional context was provided. Adding the semantic model definition gave the agent a complete understanding of the data model and eliminated issues with broken field bindings. Adding a visual reference, such as a .pbit template or inspiration image, further improved the quality of the user interface and overall report design.

The experience also highlighted an important consideration for thin reports: when the semantic model is managed as a separate asset, bringing the model definition into the local project folder provides the agent with the metadata it needs to work effectively. Without that context, the agent will struggle to create reliable, data-bound visuals.

The pattern was clear throughout the exercise: every increase in context led to a better result. First came the report definition, then the semantic model, and finally the design reference. Each layer enabled the agent to make more informed decisions and produce a higher-quality outcome. As these authoring capabilities continue to evolve, the combination of PBIP, semantic model metadata, and design assets provides a strong foundation for faster, more collaborative, and more intelligent Power BI report development.



# Reference
* [Power BI Desktop Bridge overview](https://learn.microsoft.com/en-us/power-bi/developer/agentic/power-bi-desktop-bridge-overview)
* [Power BI Report Authoring skill overview](https://learn.microsoft.com/en-us/power-bi/developer/agentic/power-bi-report-authoring-skill-overview)
* [Power BI Report Design skill overview](https://learn.microsoft.com/en-us/power-bi/developer/agentic/power-bi-report-design-skill-overview)
* [Power BI Report Planner skill overview](https://learn.microsoft.com/en-us/power-bi/developer/agentic/power-bi-planner-fabric-skill-overview)
* [Power BI MCP servers overview](https://learn.microsoft.com/en-us/power-bi/developer/mcp/mcp-servers-overview)
* [Skills for Fabric marketplace (GitHub)](https://github.com/microsoft/skills-for-fabric)
* [PowerBI Authoring plugin (GitHub)](https://github.com/microsoft/skills-for-fabric/tree/main/plugins/powerbi-authoring)
* [Install GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
* [Demo video](https://www.youtube.com/watch?v=pDRSXOK6fq0)