My previous post, [Accelerating Power BI Report Development with GitHub Copilot Agent and the Power BI Report Authoring Skill](https://github.com/ivinnyaraujo/sql-database-analyticsengineer-powerbi/wiki/Accelerating-Power-BI-Report-Development-with-GitHub-Copilot-Agent-and-the-Power-BI-Report-Authoring-Skill), shows how to use GitHub Copilot for AI-assisted Power BI development.

This article covers the equivalent setup using Claude Code, allowing developers who already have access to an eligible Claude licence to use the same Microsoft Power BI Report Authoring Skill with Claude as the AI coding agent.

The skill enables Claude Code to work directly with Power BI Project (.pbip) and Power BI Report (PBIR) files and can accelerate:

Report planning and design
Creating and modifying report pages
Adding and formatting visuals
Working with semantic models and existing measures
Validating report definitions
Iterating on existing Power BI reports

The setup is:

```text
Claude Code
    ↓
Microsoft Skills for Fabric
    ↓
powerbi-authoring plugin
    ↓
Power BI Report + Semantic Model skills
    ↓
PBIP / PBIR / Power BI Desktop
```

---

## Prerequisites

You need:

- Power BI Desktop
- Claude Code
- An eligible Claude subscription, such as Pro, Team, or Enterprise
- Git
- A Power BI Project (`.pbip`)

---

## 1. Check Git

Open PowerShell:

```powershell
git --version
```

If Git is not installed:

```powershell
winget install --id Git.Git -e --source winget
```

Restart PowerShell and verify:

```powershell
git --version
```

---

## 2. Install Claude Code

Check whether Claude Code is already installed:

```powershell
claude --version
```

If it is not installed:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Restart PowerShell and check again:

```powershell
claude --version
```

### If `claude` is not recognised

Check whether the executable exists:

```powershell
Test-Path "$env:USERPROFILE\.local\bin\claude.exe"
```

Test it directly:

```powershell
& "$env:USERPROFILE\.local\bin\claude.exe" --version
```

If this works, add Claude to the current PowerShell session:

```powershell
$env:Path += ";$env:USERPROFILE\.local\bin"
```

For a permanent fix, add the following directory to the Windows user `Path` environment variable:

```text
%USERPROFILE%\.local\bin
```

---

## 3. Check the Claude Licence and Account

Start Claude Code:

```powershell
claude
```

Inside Claude Code:

```text
/status
```

Check:

- Login method
- Organisation
- Account/email
- Current model

This is useful when an organisation requires development to use an approved Claude Team or Enterprise licence.

You can also check usage with:

```text
/usage
```

---

## 4. Add Microsoft's Skills for Fabric

Inside Claude Code:

```text
/plugin marketplace add microsoft/skills-for-fabric
```

A successful result should show something similar to:

```text
Successfully added marketplace: fabric-collection
```

---

## 5. Install Power BI Authoring

Inside Claude Code:

```text
/plugin install powerbi-authoring@fabric-collection
```

If asked for installation scope, select:

```text
Install for you (user scope)
```

This makes the Power BI skill available across different projects.

Reload the plugins:

```text
/reload-plugins
```

Verify the installed skills:

```text
/skills
```

The plugin provides Power BI report and semantic model authoring capabilities.

---

## 6. Open a Power BI Project

Exit Claude:

```text
/quit
```

Navigate to the folder containing the `.pbip` project:

```powershell
cd "C:\PowerBI\MyProject"
```

Start Claude from that folder:

```powershell
claude
```

This means the Power BI Authoring Skill stays installed globally for the user, while the Power BI project being developed can be changed dynamically.

For example:

```powershell
cd "C:\PowerBI\Project-A"
claude
```

or:

```powershell
cd "C:\PowerBI\Project-B"
claude
```

---

## 7. Analyse the Existing Report First

Before allowing Claude to change anything, start with:

```text
Use the Power BI Report and Semantic Model Authoring skills to analyse
the PBIP project in the current directory.

Do not modify any files.

Review:

- tables and relationships
- measures and KPIs
- report pages
- visuals
- filters and slicers
- navigation
- report structure

Summarise the existing solution and recommend improvements.

Do not implement anything until I approve the proposed changes.
```

---

## 8. Design the Report

After Claude understands the existing project:

```text
Using the Power BI Report skill and the semantic model already analysed,
propose an improved report design.

Do not modify the project yet.

For each proposed page include:

- page name
- business purpose
- KPIs
- visuals
- slicers
- navigation
- drill-through where appropriate

Reuse existing measures wherever possible.

Follow Power BI design and accessibility best practices.

Wait for my approval before making changes.
```

---

## 9. Implement the Report

Once the proposed design has been approved:

```text
Implement the approved report design using the Power BI Report skill.

Modify the PBIP/PBIR files in the current project.

Requirements:

- preserve existing business logic
- reuse existing measures where possible
- use native Power BI visuals where appropriate
- maintain consistent formatting
- follow accessibility best practices
- validate the report after making changes
- do not publish anything to Fabric

At the end, summarise all files that were modified.
```

---
## Resume Your Claude Code Session

Building or refining a Power BI report may take multiple development sessions across several days. Rather than starting a new Claude Code conversation each time, you can resume an earlier session and continue with the existing context.

This is particularly useful because Claude may already have analysed the semantic model, report structure, requirements, pages, visuals, and previous design decisions.

Start by navigating back to the same Power BI project folder:

```powershell
cd "C:\PowerBI\MyProject"
```

### Continue the Most Recent Session

To reopen the most recent Claude Code conversation from that project folder:

```powershell
claude --continue
```

This is the quickest option when you simply want to carry on from where you left off.

### Choose a Previous Session

If you have multiple previous sessions and want to choose which one to continue:

```powershell
claude --resume
```

Claude Code will display previous sessions so you can select the appropriate conversation.

<img width="1372" height="243" alt="image" src="https://github.com/user-attachments/assets/93b9baee-d28b-406c-bef7-e4673551767d" />

### Resume from Inside Claude Code

If Claude Code is already running, you can also use:

```text
/resume
```

Then select the previous conversation you want to continue.

### Example Multi-Day Workflow

```text
Day 1
Analyse → Design → Approve
        ↓
Exit Claude Code
        ↓
Day 2
claude --continue
        ↓
Build → Validate → Review
        ↓
Exit Claude Code
        ↓
Day 3
claude --continue
        ↓
Refine → Validate → Review
```

Resuming the existing session helps preserve the development context and reduces the need to repeatedly explain the report structure, requirements, and previously agreed design decisions.

> **Tip:** Start Claude Code from the same PBIP project directory used for the original development session. If you are unsure which conversation to resume, use `claude --resume` instead of `claude --continue` so you can select the appropriate session.

---

## Recommended Workflow

```text
PBIP Project
    ↓
Claude analyses the semantic model and report
    ↓
Claude proposes a report design
    ↓
Developer reviews and approves
    ↓
Claude modifies PBIR/PBIP
    ↓
Validate
    ↓
Review in Power BI Desktop
    ↓
Iterate
```

---

## Troubleshooting

### Git is not recognised

Install Git:

```powershell
winget install --id Git.Git -e --source winget
```

Restart PowerShell and verify:

```powershell
git --version
```

### Claude is not recognised

Temporarily add Claude to the current PowerShell session:

```powershell
$env:Path += ";$env:USERPROFILE\.local\bin"
```

Then:

```powershell
claude --version
```

### Power BI skills are not visible

Inside Claude:

```text
/reload-plugins
```

Then:

```text
/skills
```

If necessary, restart Claude Code.

---

## Key Benefit

This approach combines **Claude Code as the AI agent** with Microsoft's **Power BI-specific authoring skills**.

Instead of using a generic AI assistant to describe how to build a dashboard, Claude can work against the actual Power BI project and understand:

- Semantic model structure
- Tables and relationships
- Measures
- Report pages
- Visuals
- PBIR definitions

The result is a more practical AI-assisted development workflow:

**Analyse → Design → Approve → Build → Validate → Review → Iterate**