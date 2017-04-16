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
          <td colspan="1">7.3.x</td>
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
    <p>No specific steps involved in handling ColdFusion files for analysis.</p>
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
                <ri:attachment ri:filename="image2015-10-12 17:37:59.png"/>
              </ac:image>
            </div>
          </td>
          <td>ColdFusion Form</td>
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
                <ri:attachment ri:filename="image2015-10-12 17:46:25.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">ColdFusion IF statement</td>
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
                <ri:attachment ri:filename="image2015-10-12 17:46:52.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">ColdFusion Script</td>
        </tr>
        <tr>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:45:42.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">ColdFusion Stored Procedure</td>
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
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:45:15.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">ColdFusion Transaction</td>
        </tr>
        <tr>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image ac:thumbnail="true" ac:width="32">
                <ri:attachment ri:filename="image2015-10-12 17:45:42.png"/>
              </ac:image>
            </div>
          </td>
          <td colspan="1">JFunction</td>
        </tr>
        <tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion Execute</td>
        </tr>
        <tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion MailSend</td>
        </tr>
        <tr>
          <td colspan="1"> </td>
          <td colspan="1">ColdFusion Fuse Action</td>
        </tr>
      </tbody>
    </table>
    <p> </p>
    <h2>6.2 Links</h2>
    <table class="wrapped">
      <tbody>
        <tr>
          <th>
            <span style="color: rgb(0,0,0);">Source</span>
          </th>
          <th>Link type</th>
          <th>Target</th>
          <th>Example</th>
        </tr>
        <tr>
          <td>ColdFusion Function</td>
          <td>BelongsTo Link</td>
          <td> </td>
          <td>
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-10-14 17:45:56.png"/>
              </ac:image>
            </div>
          </td>
        </tr>
        <tr>
          <td>
            <span>ColdFusion IF statement</span>
          </td>
          <td>
            <span>BelongsTo Link</span>
          </td>
          <td> </td>
          <td>
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-10-14 17:47:34.png"/>
              </ac:image>
            </div>
          </td>
        </tr>
        <tr>
          <td> </td>
          <td> </td>
          <td> </td>
          <td>
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-10-14 17:49:16.png"/>
              </ac:image>
            </div>
          </td>
        </tr>
        <tr>
          <td colspan="1">ColdFusion Template to ColdFusion Function</td>
          <td colspan="1"> </td>
          <td colspan="1"> </td>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-10-14 17:51:18.png"/>
              </ac:image>
            </div>
          </td>
        </tr>
        <tr>
          <td colspan="1">ColdFusion Function to ColdFusion Query</td>
          <td colspan="1"> </td>
          <td colspan="1"> </td>
          <td colspan="1">
            <div class="content-wrapper">
              <ac:image>
                <ri:attachment ri:filename="image2015-10-14 17:53:27.png"/>
              </ac:image>
            </div>
          </td>
        </tr>
      </tbody>
    </table>
    <h2>6.3 Quality Rules</h2>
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
          <td>2351124</td>
          <td>ColdFusion: Avoid Scripts with a high Fan-out</td>
        </tr>
        <tr>
          <td>2351126</td>
          <td>ColdFusion: Avoid Scripts with a high Fan-in</td>
        </tr>
        <tr>
          <td>2351128</td>
          <td>ColdFusion: Avoid Templates with a high Fan-out</td>
        </tr>
        <tr>
          <td>2351130</td>
          <td>ColdFusion: Avoid Templates with a high Fan-in</td>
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
          <td>2351182</td>
          <td>ColdFusion: Avoid Scripts with high Cyclomatic Complexity</td>
        </tr>
        <tr>
          <td>2351184</td>
          <td>ColdFusion: Avoid Templates with high Cyclomatic Complexity</td>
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
          <td>2351320</td>
          <td>ColdFusion: Avoid unreferenced Scripts</td>
        </tr>
        <tr>
          <td>2351322</td>
          <td>ColdFusion: Avoid unreferenced Functions</td>
        </tr>
        <tr>
          <td>2351324</td>
          <td>ColdFusion: Avoid unreferenced Templates</td>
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
          <td>2351380</td>
          <td>ColdFusion: Naming convention on Script</td>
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
          <td>ColdFusion: Naming convention on Template</td>
        </tr>
        <tr>
          <td>2351388</td>
          <td>ColdFusion: Naming convention on Form</td>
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
          <td>2351422</td>
          <td>ColdFusion: Avoid code lines longer than 80 characters in Scripts</td>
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
          <td>2351444</td>
          <td>ColdFusion: Avoid undocumented Scripts</td>
        </tr>
        <tr>
          <td>2351446</td>
          <td>ColdFusion: Avoid Scripts with a low comment/code ratio</td>
        </tr>
        <tr>
          <td>2351448</td>
          <td>ColdFusion: Avoid undocumented Templates</td>
        </tr>
        <tr>
          <td>2351450</td>
          <td>ColdFusion: Avoid Templates with a low comment/code ratio</td>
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
            <strong>61018: Efficiency - Memory, Network and Disk Space Management</strong>
          </td>
        </tr>
        <tr>
          <td>
            <span style="color: rgb(192,192,192);">2351480</span>
          </td>
          <td>
            <span style="color: rgb(192,192,192);">ColdFusion: Always Use Application.cfm and OnRequestEnd.cfm</span>
          </td>
        </tr>
        <tr>
          <td>2351482</td>
          <td>ColdFusion: Avoid using cffile for file access</td>
        </tr>
        <tr>
          <td>2351484</td>
          <td>ColdFusion: Avoid using cfdump without IsDebugMode</td>
        </tr>
        <tr>
          <td>2351486</td>
          <td>ColdFusion: Avoid using inline-IF (IIF)</td>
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
            <strong>61024: Programming Practices - Structuredness</strong>
          </td>
        </tr>
        <tr>
          <td>2351720</td>
          <td>ColdFusion: Avoid Break in loops</td>
        </tr>
      </tbody>
    </table>
    <table class="wrapped">
      <tbody>
        <tr>
          <td>XXX</td>
          <td>
            <strong>66069: Programming Practices - Unexpected Behavior</strong>
          </td>
        </tr>
        <tr>
          <td>2351760</td>
          <td>ColdFusion: Avoid missing cfdefaultcase in cfswitch construct</td>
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
          <td>ColdFusion: Avoid Templates with more than X Functions</td>
        </tr>
        <tr>
          <td>2351862</td>
          <td>ColdFusion: Avoid Templates with more than X Scripts</td>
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
          <td>2351882</td>
          <td>ColdFusion: Avoid Scripts with more then XX Lines of Code</td>
        </tr>
        <tr>
          <td>2351884</td>
          <td>ColdFusion: Avoid Templates with more then XX Lines of Code</td>
        </tr>
      </tbody>
    </table>
    <h1>7. Known Limitations</h1>
    <p>
      <span>&lt;&lt;TO ADD&gt;&gt;</span>
    </p>
    <h1>8. Analysis strategy</h1>
    <p>
      <ac:link>
        <ri:page ri:content-title="ColdFusion Analysis Configurations"/>
      </ac:link>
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
          <td> </td>
          <td> </td>
          <td> </td>
        </tr>
      </tbody>
    </table>
    <p> </p>
    <br/>
    <p> </p>
  </div>
</div>
