> **Warning:** The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
>
> The extension is published under GNU LGPL v3 open source license.

> **Pre-requisites:** When migrating from version 2.2.1 or older to version 3.0.0 or newer, run the following queries in 3 databases:
>
> ```sql
> select METAMODEL_PURGETYPE(IdTyp) from Typ where idtyp between 2351000 and 2351999;
> select METAMODEL_PURGECATEGORY(IdCat) from Cat where IdCat between 2351000 and 2351999;
> select METAMODEL_PURGEPROPERTY(IdProp) from Prop where IdProp between 2351000 and 2351999;
> ```

**Target audience:** AI Admins who need to analyze applications which use ColdFusion

# 1. Description

This extension provides support (objects, links, technical size and quality rules) for analyzing ColdFusion applications.

## 1.1 In what situation should you install this plug-in?

The basic idea is that CAST should be able to analyze a ColdFusion application, and provide a framework to deliver maintainability and quality indexes.

# 2. CAST AIP compatibility

This profile:

| CAST AIP release | Supported |
|------------------|-----------|
| 8.3.x            | ✅        |
| 8.4.x            | ✅        |
| Quality Rules    | **CSS / PostgreSQL**   |

# 3. Prerequisites

| | |
|---|---|
| ✅ | An installation of any compatible release of CAST AIP (see table above) |

# 4. Installation instructions

Please refer to the CAST Standard documentation for installation instructions for AIP Extensions - use the Extension Downloader for that purpose.

# 5. Packaging, delivering and analyzing your source code

| Source code type | Required extension | Comments |
|---|---|---|
| ColdFusion template file | `.cfm`; `.cfml` | CF Markup Language |
| ColdFusion Components file | `*.cfc` | Must be delivered if exists. |

# 6. What results can you expect?

Once the analysis/snapshot generation has completed, you can view the results in the normal manner. The following **objects** and **links** will be displayed in CAST Enlighten - the list of Quality rules is also provided if applicable.

## 6.1 Objects

| Description |
|---|
| ColdFusion Component |
| ColdFusion Function |
| ColdFusion Query |
| ColdFusion Template |
| ColdFusion MailSend |
| ColdFusion Invoke |
| ColdFusion File |
| ColdFusion FTP |
| ColdFusion Http |
| ColdFusion WebService |
| ColdFusion CFC |
| ColdFusion CFM |

## 6.2 Internal Links between ColdFusion Objects

| Source | Link type |
|---|---|
| Call from CFInvoke to CFFunction | Call Link |
| Call from CFInvoke to CFQuery | Call Link |
| CFTemplate to CFComponent using CFFunction | Link to function inside component should be unique to function based on component and function name |
| Call link from CFFunction to CFQuery | Call Link |
| Call link from CFFunction to CFFile | Call Link |
| Call link from CFFunction to CFFTP | Call Link |
| Call link from CFFunction to CFHttp | Call Link |

## 6.3 External Links between ColdFusion and Database

| Source | Link type |
|---|---|
| Call from CFQuery to Database table | US Link |
| Calls using schema and table using cfupdate | Call Link |
| Calls using schema and table using cfinsert | Call Link |
| Calls using cfstoredproc | Call Link |

## 6.4 Quality Rules

Quality Rules only related to the available artifacts in case of shifting from UA to Extension.

| ID | Rule |
|---|---|
| | **61013: Architecture - Object-level Dependencies** |
| 2351120 | ColdFusion: Avoid Functions with a high Fan-out |
| 2351122 | ColdFusion: Avoid Functions with a high Fan-in |
| 2351128 | ColdFusion: Avoid CFM's with a high Fan-out |
| 2351130 | ColdFusion: Avoid CFM's with a high Fan-in |
| | **66009: Architecture - Reuse** |
| 2351160 | ColdFusion: Avoid too many copy pasted artifacts |
| | **61009: Complexity - Algorithmic and Control Structure Complexity** |
| 2351180 | ColdFusion: Avoid Functions with high Cyclomatic Complexity |
| 2351184 | ColdFusion: Avoid CFM's with high Cyclomatic Complexity |
| | **61011: Complexity - SQL Queries** |
| 2351280 | ColdFusion: Avoid Queries with a Complex SELECT Clause |
| | **61027: Dead code (static)** |
| 2351322 | ColdFusion: Avoid unreferenced Functions |
| 2351324 | ColdFusion: Avoid unreferenced CFM's |
| | **61017: Documentation - Naming Convention Conformity** |
| 2351382 | ColdFusion: Naming convention on Function |
| 2351384 | ColdFusion: Naming convention on Query |
| 2351386 | ColdFusion: Naming convention on CFM |
| | **61006: Documentation - Style Conformity** |
| 2351420 | ColdFusion: Avoid code lines longer than 80 characters in Functions |
| 2351424 | ColdFusion: Avoid code lines longer than 80 characters in Templates |
| | **61028: Documentation - Volume of Comments** |
| 2351440 | ColdFusion: Avoid undocumented Functions |
| 2351442 | ColdFusion: Avoid Functions with a low comment/code ratio |
| 2351448 | ColdFusion: Avoid undocumented CFM's |
| 2351450 | ColdFusion: Avoid CFM's with a low comment/code ratio |
| | **66068: Efficiency - Expensive Calls in Loops** |
| 2351460 | ColdFusion: Avoid using SQL queries inside a loop |
| 2351462 | ColdFusion: Avoid instantiation in loop |
| | **61019: Efficiency - SQL and Data Handling Performance** |
| 2351540 | ColdFusion: Avoid Queries with COUNT(\*) statement |
| 2351542 | ColdFusion: Avoid Queries using JOINS on more than 4 Tables |
| 2351544 | ColdFusion: Avoid Queries using GROUP BY |
| 2351546 | ColdFusion: Avoid Queries with SELECT \* statement |
| 2351548 | ColdFusion: Avoid Queries with Subqueries |
| 2351550 | ColdFusion: Avoid Queries using NOT EXISTS |
| 2351552 | ColdFusion: Prefer UNION ALL to UNION |
| 2351554 | ColdFusion: Avoid Queries using NOT IN |
| | **61022: Volume - Number of Components** |
| 2351860 | ColdFusion: Avoid CFM's with more than X Functions |
| | **61023: Volume - Number of LOC** |
| 2351880 | ColdFusion: Avoid Functions with more than XX Lines of Code |
| 2351884 | ColdFusion: Avoid CFM's with more than XX Lines of Code |

# 7. Known Limitations

_To be added._

# 8. Analysis strategy

- ColdFusion AU will be automatically created.
- Upon analysis, there are 2 logs to look at:
  1. Universal Analyzer log
  2. Application extensions log

# 9. Extension versioning

| Version | Date | Key notes |
|---|---|---|
| 2.2.1 | 16-Apr-2017 | Fixes to the CSS SQL and ADG Metrics XML |
| 3.0.0 | 10-Sep-2018 | Automatically manage the links between the internal ColdFusion objects and links to database or writing to file or sending email/FTP |
| 3.0.1 | 30-Sep-2018 | Bug fixing release |
| 3.0.2 | 10-Dec-2018 | Bug fixing release |
| 3.0.3 | 26-Dec-2018 | Bug fixing release: fixed linking between cfquery and DB - new patterns support |
| 3.0.4 | 29-Jan-2019 | Bug fixing release: fixed linking between cfquery and DB - new patterns support |
| 3.0.5 | 22-Feb-2019 | Bug fixing release: fixed linking between cfcomponent -> cfquery |
| 3.0.6 | 06-Mar-2019 | Bug fixing release: fixed for Added/Deleted objects and snapshot failure |
| 3.0.7 | 18-Oct-2019 | Bug fixing release: [PSFLDEXT-892](https://jira.castsoftware.com/browse/PSFLDEXT-892) - fixed issue with metric "ColdFusion: Avoid Templates with more than X Functions" |
| 3.0.8 | 10-Jan-2020 | Bug fixing release: [PSFLDEXT-991](https://jira.castsoftware.com/browse/PSFLDEXT-991) - fixed issue: critical rules not appearing in ED |
| 3.0.9 | 07-Jan-2021 | Bug fixing release: [PSFLDEXT-1014](https://jira.castsoftware.com/browse/PSFLDEXT-1014) - fixed issues causing rules not appearing in ED |
| 3.0.10 | 27-May-2021 | Bug fixing release: version 3.0.7 fixed for issue with modified ColdFusion CFC and ColdFusion CFM objects having the status "Unchanged" |
| 3.0.11 | 24-Sep-2021 | Bug fixing release: fix a bug where the extension runs in non-ColdFusion analysis units |
| 4.0.0 | 27-May-2021 | Version 3.0.9 promoted to new major version since rules were removed and some links are not created anymore in this version. Fixed issue with modified ColdFusion CFC and ColdFusion CFM objects having the status "Unchanged" |
| 4.0.1 | 24-Sep-2021 | Bug fixing release: fix a bug where the extension runs in non-ColdFusion analysis units |
| 4.0.2 | 18-Jul-2022 | Bug fixing release: performance improvements |
| 4.0.3 | 27-Jul-2022 | Bug fixing release: fix a bug where counting code and comment lines ran in an infinite loop |
| 4.0.4 | 14-Mar-2023 | Bug fixing release:<br>- fix a bug where the analysis of empty files failed<br>- removed the creation of links based on Reference Patterns (it did not create valid links and took time) |
| 4.0.5 | 20-Nov-2026 | Auto discovery |
| 4.0.6 | 26-Nov-2026 | Updated Auto discovery |