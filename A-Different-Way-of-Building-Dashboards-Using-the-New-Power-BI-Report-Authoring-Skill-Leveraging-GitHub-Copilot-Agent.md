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
