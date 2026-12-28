---
title: Data security
parent: Administration and Sharing
nav_order: 28
---

# Security

In KAWA, securing the data can be done both at row (Row level Security) and column (Column level Security) level. This is always done at the data source level.

In order to configure security on data sources, users must either own them or have the 'Manage Access DataSource, Row Level Security and Column Security' permission and be granted write access on the data source.

## 1. Column level security

Column level security sets rules on one column of a data source to limit access to its values.

> **Important:** If one of the below conditions is matched, the user will **BYPASS** the column level security and see the entire dataset regardless of what is configured: User OWNS the data source, User is an application ADMIN, or User has the `Data administrator` workspace flag.

A rule targets a given Audience (Teams or individual users), and has a particular condition:

* **No restriction**: Keeps the values unaltered
* **Hide the values**: The column is shown without its values
* **Encrypt the values**: One way hash that makes the values impossible to read but preserves the repartition

**Rule for other user** defines what applies to the users that no condition names. The default is **No restriction**.

If a user is targeted by more than one rule, the most restrictive applies.

`Hide the values is more restrictive than Encrypt the values is more restrictive than No restriction`

<div data-with-frame="true"><img src="../.gitbook/assets/column_level_security.png" alt=""></div>

## 2. Row level security

Row level security will filter the rows of a given data source based on a set of rules.

> **Important:** If one of the below conditions is matched, the user will **BYPASS** the row level security and see the entire dataset regardless of what is configured: User OWNS the data source, User is an application ADMIN, or User has the `Data administrator` workspace flag.

#### a. Security Mapping

Those rules will be defined as a mapping between user or team names and particular values for dimensions.

For example:

| Team Name        | Country |
| ---------------- | ------- |
| Thunderbolts     | USA     |
| Samurai Warriors | Japan   |
| Desert Falcons   | UAE     |
| Nordic Vikings   | Sweden  |
| Nordic Vikings   | Finland |
| Amazon Jaguars   | Brazil  |

In the above table (called: Security Mapping), all users members of the `Thunderbolts` team will be allowed to see only the row in the data source whose country is USA. The secured dimension here is the Country.

Security mappings support special values:

* `#MATCH_MANY_TOKEN#` :If a user or team is assigned that value, they can see all elements of the secured dimension.
* `#BLANK_VALUE_TOKEN#` :If a user or team is assigned that value, they can see all elements with a blank value for the secured dimension.

For example:

| Team Name            | Country               |
| -------------------- | --------------------- |
| Thunderbolts         | `#MATCH_MANY_TOKEN#`  |
| Nordic Vikings       | Sweden                |
| Nordic Vikings       | Finland               |
| Nordic Vikings       | `#BLANK_VALUE_TOKEN#` |
| `#MATCH_MANY_TOKEN#` | Belgium               |

In the above table, Thunderbolts can see all Countries (including blank Countries). Nordic vikings can see: Sweden, Finland and rows without Countries. All users can see: Belgium, including the Nordic vikings.

The mapping between user or team identification is saved in a special data source called: Access Table.

<div data-with-frame="true"><img src="../.gitbook/assets/access_table.png" alt=""></div>

This type of data source behaves like a normal data source. It can be connected to external systems, CSV files etc...

Access Tables require the 'Manage Access DataSource, Row Level Security and Column Security' permission to be created.

In addition to the normal data source configuration, Access Tables require its creator to explicitly designate which column contains a user identifier. Under **Current user is identified by**, set **User identifier** to one of these:

* **User id**: The unique id of the user in KAWA, usually their email address. Do not use the **User id** shown in **Settings → User Profile**: it is a different, internal id, and it does not match any user here.
* **User perimeter**: The name of the user's current perimeter. A perimeter is a named group of users. A user can belong to several perimeters, and selects the current one in **Settings → User Profile**. For a user with no perimeter selected, only the rows whose identifier is `#MATCH_MANY_TOKEN#` apply.
* **User security teams**: The `security names` of all the security teams the user belongs to.

#### b. Security Rules

Security rules allow to define how a Security Mapping will be applied to a data source to secure it.

<div data-with-frame="true"><img src="../.gitbook/assets/rls_rule.png" alt=""></div>

Section by section on the above screenshot:

* Section 1: The name of the rule itself
* Section 2: The access table to use for that rule
* Section 3: The data source whose access we want to restrict
* Section 4: The dimension to secure (Above: we are securing `Segment` in the orders data source, matching it against the `segment` column in the security mapping)
* **Rule for missing user**: Defines what to do for users who are not present (directly or through a team) in the Security Mapping: **Allow all** or **Deny all** (the default). It is used only when at least one other rule includes the user (see [Default readers](#c.-default-readers)).

#### c. Default readers

The default readers of a data source are the users who read all its rows when no row security rule is active, or when the user is not included in any rule. Open **Permissions → Row security** on the data source and set **Default readers**:

* **Everyone in the workspace**
* **Nobody**
* **Teams and people**: only those you name

The same choice is offered in **Access Control** when you create a data source. There, **Teams and people** is shown only to users who have the workspace permission to manage row level and column security. Without it, choose **Everyone in the workspace** or **Nobody**; as the owner, you can name teams and people on the **Row security** tab once the data source is created.

A user who is not included in any rule and is not a default reader gets no rows. A view on the data source then says "No data to show: you are not among the readers of the rows of this data source."

<div data-with-frame="true"><img src="../.gitbook/assets/global_rule.png" alt=""></div>

<div data-with-frame="true"><img src="../.gitbook/assets/default_readers.png" alt=""></div>

If at least one rule includes the user, the default readers are not used. Each rule that does not include the user applies its own **Rule for missing user**.

When several rules include the user, **Access to records allowed by** decides how they combine: **Every rule** (the default) shows only the rows that every rule allows; **At least one rule** shows the rows that any of them allows.

<div data-with-frame="true"><img src="../.gitbook/assets/access_to_records.png" alt=""></div>

> **Important:** Sharing a data source, or changing its sharing later, does not change its default readers. See [Sharing Data Sources](08_01_permissions.md#id-2.2-sharing-data-sources).

#### d. Example

_fig1: Access Table:_

| User Id          | Segment              |
| ---------------- | -------------------- |
| bruce@wayne.com  | Consumer             |
| bruce@wayne.com  | Corporate            |
| lucius@wayne.com | `#MATCH_MANY_TOKEN#` |

User id column is the user identifier: The user id (not the team name)

_fig2: Data source to secure:_

| profit | category    |
| ------ | ----------- |
| 12     | Consumer    |
| 34     | Corporate   |
| 56     | R\&D        |

_Default readers_:

The default readers are set to **Nobody**.

_Rule_:

* Section 1: Segment control
* Section 2: The Access Table in fig1
* Section 3: The Data Source in fig2
* Section 4: The `category` of the data source will be paired with the `Segment` of the access table.
* **Rule for missing user**: **Deny all**, the default. It has no effect in this example: this is the only rule, so a user who is not in the access table is not included in any rule, and the default readers decide.

_Result_:

* User bruce@wayne.com will see row 1 and row 2 of the data source:

| profit | category    |
| ------ | ----------- |
| 12     | Consumer    |
| 34     | Corporate   |

* User lucius@wayne.com will see the entire data source (`#MATCH_MANY_TOKEN#` is applied):

| profit | category    |
| ------ | ----------- |
| 12     | Consumer    |
| 34     | Corporate   |
| 56     | R\&D        |

* All other users will be denied access to the rows of the data source (they are not in the access table, so the default readers apply: Nobody)
