>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

>Pre-requisites: When migrating from version 2.2.1 or older to version 3.0.0 or newer, run the following queries in 3 databases:
>select METAMODEL_PURGETYPE(IdTyp)
from Typ
where idtyp between 2351000 and 2351999;

>select METAMODEL_PURGECATEGORY(IdCat)
from Cat
where IdCat between 2351000 and 2351999;

>select METAMODEL_PURGEPROPERTY(IdProp)
from Prop
where IdProp between 2351000 and 2351999;

<div style="margin-left: 0.0px;">
  <h1 class="pagetitle">
    <ac:structured-macro ac:macro-id="b8bbe41c-8f03-448a-aa06-d5be0900ed52" ac:name="toc" ac:schema-version="1"/>
  </h1>
</div>
<div class="view">
  <div class="wiki-content group">
    <p> </p>
    <p>
      <strong>Target audience: </strong>AI Admins who need to analyze applications which uses ColdFusion</p>
    <h1>1. Description</h1>
    <p>This extension provides support (object, links and technical size and quality rules) for analyzing ColdFusion application</p>
    <h2>1.1 In what situation should you install this plug-in?</h2>
    <p>The basic idea is that Cast should be able to analyze a ColdFusion application, and provide a framework to deliver maintainability and quality indexes.</p>
    <h1 class="pagetitle with-breadcrumbs">
      <span class="with-breadcrumbs">2. CAST AIP compatibility</span>
    </h1>
    <p>
      <span class="with-breadcrumbs">This profile:</span>
    </p>
    <table class="wrapped">
      <tbody>
        <tr>
          <th>
            <div class="tablesorter-header-inner">CAST AIP release</div>
          </th>
          <th>
            <div class="tablesorter-header-inner">Supported</div>
          </th>
        </tr>
        <tr>
          <td colspan="1">8.x</td>
          <td colspan="1">
            <ac:emoticon ac:name="tick"/>
          </td>
        </tr>
        <tr>
          <td colspan="1">Quality Rules</td>
          <td colspan="1">
            <ul>
              <li>
                <p class="_mce_tagged_br">
                  <strong>CSS</strong>
                </p>
              </li>
              <li>
                <p class="_mce_tagged_br">ORA (missing)</p>
              </li>
              <li>
                <p class="_mce_tagged_br">TSQL (missing)</p>
              </li>
            </ul>
          </td>
        </tr>
      </tbody>
    </table>
    <h1>3. Prerequisites</h1>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>
            <ac:emoticon ac:name="tick"/>
          </td>
          <td>An installation of any compatible release of CAST AIP (see table above)</td>
        </tr>
      </tbody>
    </table>
    <h1>4. Installation instructions</h1>
    <p>Please refer to the CAST Standard documentation for installation instructions for AIP Extensions - use the Extension Downloader for that purpose</p>
    <h1>5. Packaging, delivering and analyzing your source code</h1>
    <table class="wrapped">
      <thead>
        <tr>
          <th>
            <div class="tablesorter-header-inner">Source code type</div>
          </th>
          <th>
            <div class="tablesorter-header-inner">Required extension</div>
          </th>
          <th>
            <div class="tablesorter-header-inner">comments</div>
          </th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>ColdFusion template file</td>
          <td>*.cfm;*.cfml</td>
          <td>CF Markup Language</td>
        </tr>
        <tr>
          <td>ColdFusion Components file</td>
          <td>*.cfc</td>
          <td>Must be delivered if exists.</td>
        </tr>
      </tbody>
    </table>
    <h1>6. What results can you expect?</h1>
    <p>
      <span>Once the analysis/snapshot generation has completed, you can view the results in the normal manner. The following </span>
      <strong>objects</strong>
      <span>, </span>
      <strong>links</strong>
      <span> will be displayed in CAST Enlighten - the list of Quality rules is also provide if applicable</span>
    </p>
    <h2>6.1 Objects</h2>
    <table class="wrapped">
      <tbody>
        <tr>
          <th>Icon</th>
          <th>Description</th>
        </tr>
        <tr>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:37:11.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">ColdFusion Component</td>
        </tr>
        <tr>
          <td>
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:45:42.png"/>
              </ac:image>
            </div>
          </td>
          <td>
            <p>ColdFusion Function</p>
          </td>
        </tr>
        <tr>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:45:42.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">ColdFusion Query</td>
        </tr>
        <tr>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:44:46.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">ColdFusion Template</td>
        </tr>
        <tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion MailSend</td>
        </tr>
		<tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion Invoke</td>
        </tr>
		<tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion File</td>
        </tr>
		<tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion FTP</td>
        </tr>
		<tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion Http</td>
        </tr>
		<tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion WebService</td>
        </tr>
		<tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion CFC</td>
        </tr>
		<tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion CFM</td>
        </tr>
      </tbody>
    </table>
    <p> </p>
    <h2>6.2 Internal Links between ColdFusion Objects</h2>
    <table class="wrapped">
      <tbody>
        <tr>
          <th>
            <span style="color: rgb(0,0,0);">Source</span>
          </th>
          <th>Link type</th>
        </tr>
        <tr>
          <td>Call from CFInvoke to CFFunction</td>
          <td>Call Link</td>
        </tr>
		<tr>
          <td>Call from CFInvoke to CFQuery</td>
          <td>Call Link</td>
        </tr>
        <tr>
          <td>
            <span>CFTemplate to CFComponent using CFFunction</span>
          </td>
          <td>
            <span>Link to function inside component should be unique to function based on component and function name</span>
          </td>
        </tr>
        <tr>
          <td colspan="1">Call link from CFfunction to CFquery</td>
          <td colspan="1"> Call Link</td>
        </tr
		<tr>
          <td colspan="1">Call link from CFfunction to CFFile</td>
          <td colspan="1"> Call Link</td>
        </tr>
		<tr>
          <td colspan="1">Call link from CFfunction to CFFTP</td>
          <td colspan="1"> Call Link</td>
        </tr>
		<tr>
          <td colspan="1">Call link from CFfunction to CFhttp</td>
          <td colspan="1"> Call Link</td>
        </tr>
      </tbody>
    </table>
	<h2>6.3 External Links between ColdFusion To DataBase</h2>
    <table class="wrapped">
      <tbody>
        <tr>
          <th>
            <span style="color: rgb(0,0,0);">Source</span>
          </th>
          <th>Link type</th>
        </tr>
        <tr>
          <td>Call from CFQuery to Database table</td>
          <td>US Link</td>
        </tr>
		<tr>
          <td>Calls using schema and table using cfupdate</td>
          <td>Call Link</td>
        </tr>
        <tr>
          <td>
            Calls using schema and table using cfInsert
          </td>
          <td>
            Call Link
          </td>
        </tr>
        <tr>
          <td colspan="1">Calls using cfstoredprod</td>
          <td colspan="1"> Call Link</td>
        </tr
      </tbody>
    </table>
    <h2>6.4 Quality Rules</h2>
    <p>Quality Rules only related to the available artifacts in case shifting from UA to Extension</p>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>61013: Architecture - Object-level Dependencies</strong>
          </td>
        </tr>
        <tr>
          <td>2351120</td>
          <td>ColdFusion: Avoid Functions with a high Fan-out</td>
        </tr>
        <tr>
          <td>2351122</td>
          <td>ColdFusion: Avoid Functions with a high Fan-in</td>
        </tr>
        <tr>
          <td>2351128</td>
          <td>ColdFusion: Avoid CFM's with a high Fan-out</td>
        </tr>
        <tr>
          <td>2351130</td>
          <td>ColdFusion: Avoid CFM's with a high Fan-in</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>66009: Architecture - Reuse</strong>
          </td>
        </tr>
        <tr>
          <td>2351160</td>
          <td>ColdFusion: Avoid too many copy pasted artifacts</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>61009: Complexity - Algorithmic and Control Structure Complexity</strong>
          </td>
        </tr>
        <tr>
          <td>2351180</td>
          <td>ColdFusion: Avoid Functions with high Cyclomatic Complexity</td>
        </tr>
        <tr>
          <td>2351184</td>
          <td>ColdFusion: Avoid CFM's with high Cyclomatic Complexity</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>61011: Complexity - SQL Queries</strong>
          </td>
        </tr>
        <tr>
          <td>2351280</td>
          <td>ColdFusion: Avoid  Queries with a Complex SELECT Clause</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>61027: Dead code (static)</strong>
          </td>
        </tr>
        <tr>
          <td>2351322</td>
          <td>ColdFusion: Avoid unreferenced Functions</td>
        </tr>
        <tr>
          <td>2351324</td>
          <td>ColdFusion: Avoid unreferenced CFM's</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>61017: Documentation - Naming Convention Conformity</strong>
          </td>
        </tr>
        <tr>
          <td>2351382</td>
          <td>ColdFusion: Naming convention on Function</td>
        </tr>
        <tr>
          <td>2351384</td>
          <td>ColdFusion: Naming convention on Query</td>
        </tr>
        <tr>
          <td>2351386</td>
          <td>ColdFusion: Naming convention on CFM</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>61006: Documentation - Style Conformity</strong>
          </td>
        </tr>
        <tr>
          <td>2351420</td>
          <td>ColdFusion: Avoid code lines longer than 80 characters in Functions</td>
        </tr>
        <tr>
          <td>2351424</td>
          <td>ColdFusion: Avoid code lines longer than 80 characters in Templates</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>61028: Documentation - Volume of Comments</strong>
          </td>
        </tr>
        <tr>
          <td>2351440</td>
          <td>ColdFusion: Avoid undocumented Functions</td>
        </tr>
        <tr>
          <td>2351442</td>
          <td>ColdFusion: Avoid Functions with a low comment/code ratio</td>
        </tr>
        <tr>
          <td>2351448</td>
          <td>ColdFusion: Avoid undocumented CFM's</td>
        </tr>
        <tr>
          <td>2351450</td>
          <td>ColdFusion: Avoid CFM's with a low comment/code ratio</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>66068: Efficiency - Expensive Calls in Loops</strong>
          </td>
        </tr>
        <tr>
          <td>2351460</td>
          <td>ColdFusion: Avoid using SQL queries inside a loop</td>
        </tr>
        <tr>
          <td>2351462</td>
          <td>ColdFusion: Avoid instanciation in loop</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>61019: Efficiency - SQL and Data Handling Performance</strong>
          </td>
        </tr>
        <tr>
          <td>2351540</td>
          <td>ColdFusion: Avoid Queries with COUNT(*) statement</td>
        </tr>
        <tr>
          <td>2351542</td>
          <td>ColdFusion: Avoid Queries using JOINS  on more than 4 Tables</td>
        </tr>
        <tr>
          <td>2351544</td>
          <td>ColdFusion: Avoid Queries using GROUP BY</td>
        </tr>
        <tr>
          <td>2351546</td>
          <td>ColdFusion: Avoid Queries with SELECT * statement</td>
        </tr>
        <tr>
          <td>2351548</td>
          <td>ColdFusion: Avoid Queries with Subqueries</td>
        </tr>
        <tr>
          <td>2351550</td>
          <td>ColdFusion: Avoid Queries using NOT EXISTS</td>
        </tr>
        <tr>
          <td>2351552</td>
          <td>ColdFusion: Prefer UNION ALL to UNION</td>
        </tr>
        <tr>
          <td>2351554</td>
          <td>ColdFusion: Avoid  Queries using NOT IN</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>61022: Volume - Number of Components</strong>
          </td>
        </tr>
        <tr>
          <td>2351860</td>
          <td>ColdFusion: Avoid CFM's with more than X Functions</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>61023: Volume - Number of LOC</strong>
          </td>
        </tr>
        <tr>
          <td>2351880</td>
          <td>ColdFusion: Avoid Functions with more then XX Lines of Code</td>
        </tr>
        <tr>
          <td>2351884</td>
          <td>ColdFusion: Avoid CFM's with more then XX Lines of Code</td>
        </tr>
      </tbody>
    </table>
    <h1>7. Known Limitations</h1>
    <p>
      <span>&lt;&lt;TO ADD&gt;&gt;</span>
    </p>
    <h1>8. Analysis strategy</h1>
    <p>
	<span>-	AIA should create manually an AU</span>
	</p>
	<p>
	<span>-	Upon analysis, there are 2 logs to look at : 
	</span>
	<p>
			1. Universal Analyzer log
	</p>
	<p>
			2. Application extensions log
	</p>
	</span>
    </p>
    <p> </p>
    <h1>9. Extension versioning</h1>
    <p> </p>
    <table class="wrapped">
      <thead>
        <tr>
          <th>
            <div class="tablesorter-header-inner">Version</div>
          </th>
          <th>
            <div class="tablesorter-header-inner">Date</div>
          </th>
          <th>
            <div class="tablesorter-header-inner">Key notes</div>
          </th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>2.2.1</td>
          <td>16-APR-2017</td>
          <td>Fixes to the CSS sql and ADG Metrics xml</td>
        </tr>
        <tr>
          <td>3.0.0</td>
          <td>10-Sept-2018 </td>
          <td>automatically manage the links between the internal ColdFusion objects and links to database or writing to file or sending email/ftp</td>
        </tr>
<tr>
          <td>3.0.1</td>
          <td>30-Sept-2018 </td>
          <td>bug fixing release</td>
        </tr>
<tr>
          <td>3.0.2</td>
          <td>10-Decm-2018 </td>
          <td>bug fixing release</td>
        </tr>
<tr>
          <td>3.0.3</td>
          <td>26-Decm-2018 </td>
          <td>Bug fixing release:  Fixed linking between cfquery to DB- new Patters support </td>
        </tr>
<tr>
          <td>3.0.4</td>
          <td>29-JAN-2019</td>
          <td>Bug fixing release: Fixed linking between cfquery to DB- new Patters support </td>
        </tr>
<tr>
          <td>3.0.5</td>
          <td>22-FEB-2019</td>
          <td>Bug fixing release: Fixed linking between cfcomponent -> cfquery</td>
        </tr>
<tr>
          <td>3.0.6</td>
          <td>06-MAR-2019</td>
          <td>Bug fixing release: Fixed For Added/Deleted Objects and Snapshot failure </td>
        </tr>

<tr>
          <td>3.0.7</td>
          <td>18-Oct-2019</td>
          <td>Bug fixing release: https://jira.castsoftware.com/browse/PSFLDEXT-892 Fixed For Issue with metric "ColdFusion: Avoid Templates with more than X Functions" </td>
        </tr>
<tr>
<td>3.0.8</td>
          <td>10-Jan-2020</td>
          <td>Bug fixing release: https://jira.castsoftware.com/browse/PSFLDEXT-991 Fixed For Issue Critical rules are not appearing in ED </td>
</tr>
<tr>
<td>3.0.9</td>
          <td>7-Jan-2021</td>
          <td>Bug fixing release: https://jira.castsoftware.com/browse/PSFLDEXT-1014 Fixed For Issues causing rules not appearing in ED </td>
</tr>
<tr>
<td>3.0.10</td>
          <td>27-May-2021</td>
          <td>Bug fixing release: Version 3.0.7 fixed for issue with modified ColdFusion CFC and ColdFusion CFM objects having the status "Unchanged"</td>
</tr>
<td>3.0.11</td>
          <td>24-Sep-2021</td>
          <td>Bug fixing release: fix a bug where the extension runs in non-ColdFusion analysis units.</td>
</tr>
<tr>
<td>4.0.0</td>
          <td>27-May-2021</td>
          <td>Version 3.0.9 promoted to new major version since rules were removed and some links are not created anymore in this version. Fixed for issue with modified ColdFusion CFC and ColdFusion CFM objects having the status "Unchanged"</td>
</tr>
<tr>
<td>4.0.1</td>
          <td>24-Sep-2021</td>
          <td>Bug fixing release: fix a bug where the extension runs in non-ColdFusion analysis units.</td>
</tr>
<tr>
<td>4.0.2</td>
          <td>18-July-2022</td>
          <td>Bug fixing release: Performance improvements.</td>
</tr>
<tr>
<td>4.0.3</td>
          <td>27-July-2022</td>
          <td>Bug fixing release: fix a bug where counting code and comment lines run in an infinite loop.</td>
</tr>
<tr>
<td>4.0.4</td>
          <td>14-March-2023</td>
          <td>Bug fixing release: 
          <ul>
          <li>fix a bug where the analysis of empty files failed;</li>
          <li>Removed the creation of links based on Reference Patterns. It does not create valid links and it takes time.</li>
          </ul></td>
<td>4.0.5</td>
          <td>20-November-2026</td>
          <td>Auto discovery: 
          <ul>
          <li>Auto discovery;</li>
          </ul></td>
</tr>
      </tbody>
    </table>
    <p> </p>
    <br/>
    <p> </p>
  </div>
</div>