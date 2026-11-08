As a BI developer, Power BI Desktop provides most of the functionality needed for day-to-day development. However, external tools become important when you need to **manage semantic models more efficiently, troubleshoot DAX performance, or optimise model size and memory usage**.

This article provides a quick reference for when to use **Tabular Editor, DAX Studio, and VertiPaq Analyzer**.

## Tool Overview

| Tool | Requires Separate Installation? | When to Use It | How to Use It |
|---|---|---|---|
| **Tabular Editor** | Yes | **Building and structuring semantic models**. Creating **Calculation Groups**. Managing measures and metadata at scale. Running **Best Practice Analyzer** rules. | 1. Open the model in Power BI Desktop.<br>2. Go to **External Tools → Tabular Editor**.<br>3. Make changes to measures or metadata, create calculation groups, or run the **Best Practice Analyzer**.<br>4. Save the changes back to the model. |
| **DAX Studio** | Yes | **Debugging and optimising slow DAX**. Analysing **Formula Engine vs. Storage Engine** performance. Testing complex DAX queries. | 1. Open the model in Power BI Desktop.<br>2. Go to **External Tools → DAX Studio**.<br>3. Paste or write the DAX query you want to investigate.<br>4. Enable **Server Timings**, run the query, and analyse the execution breakdown. |
| **VertiPaq Analyzer** | No, available through tools such as DAX Studio and Tabular Editor | **Reducing semantic model size and memory usage**. Identifying high-cardinality or bloated columns. Reviewing data types and compression. | **DAX Studio:** Go to **Advanced → View Metrics**.<br><br>**Tabular Editor 3:** Open **VertiPaq Analyzer**.<br><br>Review memory usage by table and column to identify optimisation opportunities. |

## Quick Guide

Use **Tabular Editor** when you are working on the **structure and maintainability of the semantic model**.

Use **DAX Studio** when a measure, visual, or query is **slow and you need to understand why**.

Use **VertiPaq Analyzer** when the semantic model is **too large, consuming excessive memory, or needs better compression**.

### Simple rule of thumb

- 🏗️ **Building or maintaining the semantic model?** → **Tabular Editor**
- ⚡ **DAX is slow and you want to know why?** → **DAX Studio**
- 📦 **Model is too large or using too much memory?** → **VertiPaq Analyzer**

These tools complement Power BI Desktop and are particularly useful when moving beyond basic report development into **semantic model engineering, performance tuning, optimisation, and production-quality BI development**.