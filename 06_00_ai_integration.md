---
title: AI Integration
nav_order: 24
---

# AI integration

## 1. AI Integration to assist configuration

In KAWA, AI is integrated in various places to assist you configuring your data models and analytics.

### 1.1 Formula editor

Within the sheet section, the formula editor comes with an AI section that can write formulas from a description in natural language.

<div data-with-frame="true"><img src=".gitbook/assets/ai_assist1.png" alt=""></div>

The AI also provides a list of suggested prompts that you can leverage.

### 1.2 Chart creation

When creating new charts, the AI can help by generating the appropriate configuration from a prompt.

<div data-with-frame="true"><img src=".gitbook/assets/ai_assist2.png" alt=""></div>

Like for the formulas, it suggests a list of relevant charts that you can use.

### 1.3 Python script generation

From within the Script section, you can use AI to generate scripts with the correct syntax, tailored to your data and context.

<div data-with-frame="true"><img src=".gitbook/assets/ai_assist3.png" alt=""></div>

## 2. AI Agents and Metadata

### 2.1 AI Agents

An AI agent in KAWA is an autopilot: it operates one artifact on its own, on a schedule or on demand, by following its operating skill. Each agent acts under its own identity and with its own access rights. See the definition in [Terminology](13_00_terminology.md#agent).

Agents are created and changed in [Riyu](riyu-ai-co-builder.md). In KAWA they are read-only: the **Agents** page shows what each agent does, when it runs and who it is shared with.

#### 2.1.1 The Agents page

Open the **Agents** page from the robot icon in the left menu. The page requires the **Manage AI agents** workspace permission.

<div data-with-frame="true"><img src=".gitbook/assets/ai_agents1.png" alt=""></div>

* Search for an agent by name, and filter the list with **All**, **Favorites**, **Mine** or **Shared**.
* The list shows the **Name** (marked **SHARED** when the agent is shared), **Creation date**, **Last modification** and **Owner**.
* In **Actions**, the star adds the agent to your favorites. The **⋮** menu holds **Add to favorites**, **Share**, **Copy Tag** and **Delete**.
* **Copy Tag** copies the agent's tag, its stable name. Applications and the `kawa` command line read an agent's runs by its tag.
* **Delete** is available only to the owner of the agent and to KAWA administrators. Deleting an agent also deactivates its own user.

#### 2.1.2 Creating an agent

Agents are created in Riyu, inside a project. Open the project, go to its **Autopilots** tab and click **New autopilot**. The wizard has three steps:

1. **Artifact**: pick the artifact to operate. An agent operates one artifact.
2. **Skill**: choose where the operating skill comes from. **Use an existing skill** lists the operating skills of the project written for this artifact. **Generate a new skill** adds a **Generate** step, where Riyu writes the skill and its flight plan from your brief and the artifact.
3. **Identity**: set the name, the model, the schedule and the **AI allowance**, then click **Create**.

<div data-with-frame="true"><img src=".gitbook/assets/riyu_wizard_skill.png" alt=""></div>

The **AI allowance** is the number of tokens the agent may use per day and per month on its own runs. It is prefilled with 150,000 per day and 3,000,000 per month, and both values must be above zero. The agent's KAWA API key is created automatically.

<div data-with-frame="true"><img src=".gitbook/assets/riyu_wizard_identity.png" alt=""></div>

To learn more about projects and artifacts, see [Riyu](riyu-ai-co-builder.md).

#### 2.1.3 What an agent is made of

<div data-with-frame="true"><img src=".gitbook/assets/agent_settings.png" alt=""></div>

| Block       | Field                | What it means                                                                                                |
| ----------- | -------------------- | ------------------------------------------------------------------------------------------------------------ |
| Skill brief |                      | The brief Riyu generated the operating skill from. It is not shown when an existing skill was picked.        |
| Definition  | Display name         | The name of the agent.                                                                                       |
|             | Description          | A short description.                                                                                         |
|             | Behaviour            | **Quicker, routine tasks** or **Harder, complex tasks**. See below.                                          |
|             | Operating skill      | The skill the agent follows. The eye icon opens it (see 2.1.4).                                              |
|             | Priority skills      | Other skills the agent reads after its operating skill.                                                      |
|             | Artifacts to operate | The one artifact the agent operates.                                                                         |
| Schedule    | On / off             | Turns scheduled runs on or off.                                                                              |
|             | Frequency            | **Manual only**, **Every N min**, **Hourly**, **Daily** or **Weekly**, with the time fields that go with it. |
|             | Time zone            | The time zone of the schedule. The page header sums it up, for example "Daily at 07:30 (America/New_York)".  |
| Identity    | Runs as              | The agent's own KAWA user. Scheduled runs use its access rights.                                             |

<div data-with-frame="true"><img src=".gitbook/assets/agent_schedule.png" alt=""></div>

**Behaviour** sets the size of the model the agent runs on. Where the administrator offers several models, Riyu shows a **Model** list instead (for example Opus, Sonnet and Haiku), and the agent runs on the model picked there. Otherwise Riyu shows the behaviours, including **Quickest** for simple checks. The KAWA page always shows the behaviour, not the model.

{% hint style="info" %}
To change an agent, open it in Riyu. Changes are not made from KAWA.
{% endhint %}

#### 2.1.4 Operating skill and flight plan

The operating skill tells the agent what to do. Click the eye icon next to **Operating skill** to read it.

<div data-with-frame="true"><img src=".gitbook/assets/agent_operating_skill.png" alt=""></div>

* `SKILL.md` describes the activity and its objectives.
* `references/autopilot.toml` is the flight plan: what the agent reads and writes (sheets, data sources, workflows, artifacts), the steps of a run and the checks (gates) it must clear before the run closes.
* The tabs at the top (**v1**, **v2**, …) show the versions of the skill.

Changes to the flight plan syntax are listed in the [kawa-dsl release notes](12_00_release_notes/python/kawa-dsl.md).

#### 2.1.5 Runs

* A scheduled run always uses the agent's own access rights.
* In Riyu, **Run now** on the agent's page starts a run with your own rights (**Run as me**). The arrow next to it also offers **Run as the autopilot**, which uses the agent's own rights, as scheduled runs do.
* **Run as me** is available only to people who can change the agent. For people with the **Runner** level, **Run now** runs it as the autopilot. Viewers can see the agent but cannot run it.
* The agent's AI allowance (tokens per day and per month) covers its own runs: scheduled runs and **Run as the autopilot**. A run started with **Run as me** uses your own [AI token budget](08_00_administration/08_03_ai_token_budgets.md).
* The run history and run reports are in Riyu. For each run, the table shows when it started, its trigger (**Scheduled** or **Manual**), who started it, whose rights it used, the model, the status, the steps, the tokens and the duration.

<div data-with-frame="true"><img src=".gitbook/assets/riyu_autopilot_run.png" alt=""></div>

In KAWA, **Details** at the top right shows the creator, the general access of the agent, and its creation and update dates. **Next run** and **Activity** are not reported to KAWA yet: see them in Riyu.

<div data-with-frame="true"><img src=".gitbook/assets/agent_details.png" alt=""></div>

#### 2.1.6 Sharing and access

An agent is shared with the **Share agent** dialog, from **Share** at the top right or from the **⋮** menu. See [Sharing AI agents, skills and Python tools](08_00_administration/08_01_permissions.md#id-2.7-sharing-ai-agents-skills-and-python-tools).

An agent is also a member of the workspace: it appears under the **Agents** filter in **Settings → Permissions**. It needs access to the data its flight plan names. In Riyu, **Access** lists what the agent needs and whether it has it, and **Fix** gives what is missing, as far as your own rights allow.

<div data-with-frame="true"><img src=".gitbook/assets/riyu_autopilot_access.png" alt=""></div>

| Action                                   | Who can do it                                                                       |
| ---------------------------------------- | ----------------------------------------------------------------------------------- |
| See the agent in the list, open its page | Members the agent is shared with who have the **Manage AI agents** permission       |
| Run the agent                            | **Run as the autopilot**: people with the **Runner** level or above. **Run as me**: only people who can change it |
| Change the agent                         | In Riyu only                                                                        |
| Delete the agent                         | The owner and KAWA administrators                                                   |

### 2.2 Sheet Metadata

The AI features that assist configuration (formulas, formula and chart suggestions, mappings and dashboards) work better when they know what the sheet means. They read the column descriptions and the AI context of the sheet. You write both in the sheet model: **Model**, then the **Columns** and **AI Metadata** tabs.

#### a. Column descriptions

In the **Columns** tab, each column shows its description under its name. Click **Add a description** to write one, or use **⋮** > **Update description**. **Describe N empty** asks the AI to suggest the missing descriptions: review them, then apply the ones you want. The **No description** filter lists the columns that still have none.

<div data-with-frame="true"><img src=".gitbook/assets/column_descriptions.png" alt=""></div>

#### b. AI Metadata

The **AI Metadata** tab holds the AI context of the sheet. Click **Apply** to save your changes.

<div data-with-frame="true"><img src=".gitbook/assets/ai_metadata.png" alt=""></div>

| Part                      | What it does |
| ------------------------- | ------------ |
| **AI context**            | Free text, up to 5000 characters: the rules that span columns, for example what "revenue" means in this sheet. |
| **Example questions**     | Up to 10 typical questions about the sheet, 200 characters each. |
| **Columns in AI context** | The columns of the sheet, with their descriptions. The **Include** switch leaves a column out of the export and of the context used to suggest descriptions. It does not hide the column from the other AI features. Descriptions are edited in the **Columns** tab; **Fix N in Columns** opens the ones without a description. |
| **Context completeness**  | A checklist: AI context, column descriptions, excluded columns, sample rows. |
| **Sample rows**           | **Send a few sample rows** lets the AI see a few real values of each column when it suggests descriptions. It is off by default. Values of personal-data columns are not sent for these suggestions. |
| **Export**                | Downloads a text file with the sheet name, the AI context and the included columns (type, name and description). |

## 3. Connecting KAWA to your LLM through the Chat API

This section is reserved for platform administrators with an ADMIN account. In order to connect to a LLM, KAWA must be configured to an Open AI API on any provider. The API must be strictly compatible with Open AI specifications. Please contact support@kawa.ai for any requests to adjust KAWA to your API.

Examples of compatible providers:

* DeepSeek ([DeepSeek API](https://api-docs.deepseek.com/))
* OpenAI ([OpenAI API](https://platform.openai.com/docs/api-reference/chat))
* Groq Cloud ([Groc Cloud API](https://console.groq.com/docs/overview))
* Azure Open AI ([Azure OpenAI API](https://learn.microsoft.com/en-us/azure/ai-services/openai/reference))

We can provide connectivity to the following providers on request.

* Claude AI
* Mistral AI
* Gemini

> In order for KAWA to be fully operational, your model MUST support function calling through the `tools` parameter in the Completion API.

This configuration is done through the KAWA Python SDK. Please cf [Kawa SDK on Github](https://github.com/kawa-analytics/kywy-documentation) to install the SDK.

```python
from kywy.client.kawa_client import KawaClient as K

kawa = K.load_client_from_environment()
cmd = kawa.commands

# Command to configure OPEN AI Completion API
# CF the below table for the list of available parameters.
cmd.replace_configuration('OpenAiConfiguration', {
    'activated': True, 
    'supportsStreaming': True,
    'openAiApiKey': 'sk-.........',
    'model':'gpt-4o',
    'openAiApiUrl': 'https://api.openai.com/v1',
})
```

List of configuration parameters to configure the connection the the completion API:

> There is NO need to restart the KAWA platform for these parameters to be taken in account.

| Parameter                 | Required | Default Value             | Description                                                                                                                                                                 |
| ------------------------- | -------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| activated                 | Yes      | False                     | Set to True to enable AI support.                                                                                                                                           |
| supportsStreaming         | No       | True                      | Set to True if the API supports Server Sent Events                                                                                                                          |
| openAiApiKey              | Yes      | Empty text                | Use your provider's API Key. If omitted, AI support will be disabled                                                                                                        |
| model                     | Yes      | gpt-4o                    | The LLM to use. Check with your provider for the list of available models                                                                                                   |
| openAiApiUrl              | Yes      | https://api.openai.com/v1 | KAWA will use this URL: `$(openAiApiUrl)/chat/completions`                                                                                                                  |
| completionApiUrl          | No       | Empty text                | If set, KAWA will ignore `$(openAiApiUrl)` and POST requests directly on this url                                                                                           |
| additionalHeaders         | No       | Empty text                | Additional headers to send to the completion API. Syntax is: `HEADER1=VALUE1,HEADER2=VALUE2`                                                                                |
| authenticatesWithKerberos | No       | False                     | If set to True, wil authenticate to the completion API with kerberos. The prerequisite being that all the Kerberos credentials are properly configured on the host machine. |
