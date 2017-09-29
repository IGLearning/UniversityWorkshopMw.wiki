<p>
  <strong style="font-size: 20.0px;">Information</strong>
</p>
<p>
  <strong>What we are trying to achieve:</strong>
</p>
<ul style="list-style-type: square;">
  <li>
    <strong>Practice coding with precompleted code &amp; Testing</strong>
  </li>
  <li>
    <strong>Intro to common Frameworks</strong>
  </li>
  <li>
    <strong>Prepare for reality</strong>
  </li>
  <li>
    <strong>Promote IG name</strong>
  </li>
  <li>
    <strong>Make it simple (Business perspective - only buy)</strong>
  </li>
</ul>
<p>Java Goals: </p>
<ul class="ul1">
  <li class="li1">Learn Spring Boot, Dependency Injection, Java 8, JPA (if DB over .csv used)</li>
  <li class="li1">Save to SQL / CSV</li>
  <li class="li1">Complete a half implemented middle-ware application</li>
  <li class="li1">Build / Maintain REST Services and protocols</li>
  <li class="li1">Tests → Might implement some component tests as a way to check how resilient/well student's applications pass them.</li>
</ul>
<ul style="list-style-type: square;">
  <li class="li1">HTTP mappings, Deployment, Model, Networking</li>
</ul>
<p>Agenda For Middleware:</p>
<ul>
  <li style="list-style-type: none;background-image: none;">
    <ul>
      <li>Start with competition, using premade service - using either frontend or mobile</li>
      <li>They will get the opportunity to build part of the middleware service that connects to a database and the frontend</li>
      <li>Depending on time, we can change how much work there is, by deleting code </li>
      <li>Examples of tasks:<ul>
          <li>Creating an endpoint for frontend</li>
          <li>Updating live prices and frontend</li>
          <li>Maintaining concurrent connections</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
<p>
  <br/>
</p>
<hr/>
<h2>
  <strong>Development Notes</strong>
</h2>
<p>What are the deliverables for this project:</p>
<ul>
  <li>User needs to 'create' an account before they start trading</li>
  <li>User can open a position for a market</li>
  <li>Different markets are displayed</li>
  <li>Market prices changes constantly, but with a fixed 'random' increase/decreas</li>
  <li>User can close their open positions</li>
  <li>User's profit/loss is updated constantly</li>
  <li>Open position profit and loss are updated as market prices change</li>
</ul>
<p>Notes:</p>
<ul>
  <li>Single currency</li>
  <li>Only Buy (long) positions</li>
  <li>Commodities for markets</li>
  <li>Polling from front end and no middleware push architecture</li>
  <li>no persistence → makes it less complex!</li>
  <li>client money? done through front end or on creating 'account'<br/>
    <hr/>
  </li>
</ul>
<p>
  <strong>TODOs</strong>
</p>
<ac:task-list>
<ac:task>
<ac:task-id>15</ac:task-id>
<ac:task-status>incomplete</ac:task-status>
<ac:task-body>
      <strong>Check to ensure this uniqueID for clientID doesn't exist already (ensure same for open positions)</strong>
    </ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>27</ac:task-id>
<ac:task-status>complete</ac:task-status>
<ac:task-body>
      <strong>Add available funds to clientDto&amp;Model. Updated with p&amp;L changes, closing of position.</strong>
    </ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>16</ac:task-id>
<ac:task-status>incomplete</ac:task-status>
<ac:task-body>Change all asserts to use import static org.assertj.core.api.Assertions.assertThat</ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>25</ac:task-id>
<ac:task-status>incomplete</ac:task-status>
<ac:task-body>Change controller tests to not use mockMvc but call controller methods</ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>26</ac:task-id>
<ac:task-status>incomplete</ac:task-status>
<ac:task-body>Make sure that mock mvc is used in integration tests though</ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>17</ac:task-id>
<ac:task-status>complete</ac:task-status>
<ac:task-body>@Setter above the variable name (Client model) and remove setter</ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>18</ac:task-id>
<ac:task-status>complete</ac:task-status>
<ac:task-body>Have @Builder and not constructor initialisation</ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>19</ac:task-id>
<ac:task-status>complete</ac:task-status>
<ac:task-body>Check if we need both getters and setters in DTOs - Basically add @Data</ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>20</ac:task-id>
<ac:task-status>incomplete</ac:task-status>
<ac:task-body>Client ID can be hash of username plus random number, or timestamp</ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>21</ac:task-id>
<ac:task-status>complete</ac:task-status>
<ac:task-body>Add enums for like prices and marketName (market service)</ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>22</ac:task-id>
<ac:task-status>incomplete</ac:task-status>
<ac:task-body>Update workshop flow diagrams based on new naming and structure (might use it when they come to program a whole flow)</ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>23</ac:task-id>
<ac:task-status>incomplete</ac:task-status>
<ac:task-body>Update readme</ac:task-body>
</ac:task>
<ac:task>
<ac:task-id>24</ac:task-id>
<ac:task-status>complete</ac:task-status>
<ac:task-body>Rename transformer to be specific to what it is transforming e.g. ThisDtoTransformer will transform to model, ThisModelTrasnformer will transform to Dto</ac:task-body>
</ac:task>
</ac:task-list>
<p>
  <br/>
  <strong>Task ideas:</strong>
</p>
<ol>
  <li>-Intro to Lombok, and all the annotations and tell them to simplify code with these</li>
  <li>-Intro to Exceptions, and tell them to add an exception</li>
  <li>-MVC Explained, controller, swagger</li>
  <li>Swagger code addition</li>
  <li>
    <p class="_mce_tagged_br">-Explain Enums and now do enum task</p>
  </li>
  <li>
    <p class="_mce_tagged_br">-Juni tests explained &amp; mockito</p>
  </li>
</ol>
<ul style="list-style-type: square;">
  <li>Lombok -&gt; Turn getters and setters and builders to use lombok annotations</li>
  <li>Throw exceptions -&gt; Get them to create exception and throw it in the controller (NoDataFoundException)</li>
  <li>Turn market map initialisation to add ENUMS</li>
  <li>Adding code for swagger responses etc</li>
  <li>Add a few JUnit tests</li>
  <li>Last task: Get them to create the whole client flow, which is simple, using lombok</li>
  <li>Extra task ideas: improve ID generation, add an extra feature of some sorts?</li>
</ul>
<p>
  <strong>
    <br/>
  </strong>
  <strong>Nice-to-Have's:</strong>
</p>
<ol>
  <li>Leaderboard</li>
  <li>Daily High / Low price for individual markets</li>
  <li>INSERT MORE HERE</li>
</ol>
<p>
  <strong>Time spent: Catia</strong>
</p>
<p>Planning: 1day<br/>Client Flow: 1.5days<br/>MarketData Flow: 1.5days <br/>OpenPositions review: 0.5days</p>
<p>
  <br/>
</p>
<h4>Client Flow</h4>
<p>
  <ac:structured-macro ac:macro-id="54e5c8a1-3255-476a-9e9f-c613b64af40c" ac:name="gliffy" ac:schema-version="1">
    <ac:parameter ac:name="name">ClientFlow Copy</ac:parameter>
  </ac:structured-macro>
</p>
<p class="p2">
  <br/>
</p>
<h4>MarketData Flow</h4>
<p>
  <ac:structured-macro ac:macro-id="de832794-783c-40d1-8b04-9b9d9bd3834c" ac:name="gliffy" ac:schema-version="1">
    <ac:parameter ac:name="name">MarketDataFlow</ac:parameter>
  </ac:structured-macro>
</p>
<h4 class="p2">OpenPosition Flow</h4>
<p>
  <ac:structured-macro ac:macro-id="579203ca-b2b0-4ed5-ae09-3aaef4062517" ac:name="gliffy" ac:schema-version="1">
    <ac:parameter ac:name="name">Open Position Flow</ac:parameter>
  </ac:structured-macro>
</p>
<p>
  <br/>
</p>
<p>
  <br/>
</p>
<hr/>
<p>
  <br/>
</p>
<h1>Client funds calculations:</h1>
<table class="wrapped">
  <colgroup>
    <col/>
    <col/>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th>Event</th>
      <th>AvailableFunds (AF)</th>
      <th>RunningProfitAndLoss (rPL)</th>
    </tr>
    <tr>
      <td>Create new client</td>
      <td>
        <ol>
          <li>double AF = 10,000</li>
        </ol>
      </td>
      <td>
        <ol>
          <li>double rPL =0</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td>Open position</td>
      <td>
        <ol>
          <li>check iF AF &gt;= (openPrice*buySize)</li>
          <li>if true, open position</li>
          <li>AF = AF - (openPrice*buySize)</li>
        </ol>
      </td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <td>Price update</td>
      <td>
        <ol>
          <li>AF = AF - previous rPL<br/>
            <br/>3. AF = AF + recalculated rPL</li>
        </ol>
      </td>
      <td>
        <p>2. recalculate rPL</p>
      </td>
    </tr>
    <tr>
      <td colspan="1">Close position</td>
      <td colspan="1">
        <ol>
          <li>Remove position from map (closed)</li>
        </ol>
        <p>2. AF = AF - previous rPL</p>
        <p>4. AF = AF + recalculated rPL</p>
        <p>5. AF = AF + (openPrice *buySize) + ((closePrice - openPrice) * buySize) rounded to 2dp.</p>
      </td>
      <td colspan="1">
        <p>
          <br/>
        </p>
        <p>3. recalculate rPL</p>
      </td>
    </tr>
  </tbody>
</table>
<p>
  <br/>
</p>
<p>
  <br/>
</p>
<hr/>
<h1>API calls</h1>
<h2>ClientData:</h2>
<table class="wrapped relative-table" style="width: 77.2954%;">
  <colgroup>
    <col style="width: 50.0461%;"/>
    <col style="width: 25.8065%;"/>
    <col style="width: 24.1475%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th>Endpoint</th>
      <th>Incoming JSON (from frontend/mobile)</th>
      <th>Outgoing JSON (to frontend/mobile)</th>
    </tr>
    <tr>
      <td>POST /client/createClient</td>
      <td>
        <span class="sBrace structure-1" style="color: rgb(102,102,102);">{ <a/> </span>
        <br/>
        <span style="color: rgb(85,85,85);">   </span>
        <span class="sObjectK">"userName"</span>
        <span class="sColon" style="color: rgb(102,102,102);">:</span>
        <span class="sObjectV" style="color: rgb(85,85,85);">"Mike12345"</span>
        <br/>
        <span class="sBrace structure-1" style="color: rgb(102,102,102);">}</span>
      </td>
      <td>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">200 OK</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">{ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"userName"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"Mike12345"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"clientId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"client_12345"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"availableFunds"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">10000.0</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"runningProfitAndLoss"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">0.0</span>
          <br/>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">}</span>
        </p>
        <p>or</p>
        <p>400 BAD REQUEST</p>
        <p>"Username=Mike12345 is already used. Please create another one"</p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"Something went wrong when creating a new client"</span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <p>GET /client/{clientId}</p>
      </td>
      <td colspan="1">
        <span>N/A - just send clientId as </span>
        <span>path variable</span>
      </td>
      <td colspan="1">
        <p>
          <span style="color: rgb(102,102,102);">200 OK</span>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">
            <span class="sBrace structure-1" style="color: rgb(102,102,102);">{ <a/> </span>
            <br/>
            <span style="color: rgb(85,85,85);">   </span>
            <span class="sObjectK">"userName"</span>
            <span class="sColon" style="color: rgb(102,102,102);">:</span>
            <span class="sObjectV" style="color: rgb(85,85,85);">"Mike12345"</span>
            <span class="sComma" style="color: rgb(102,102,102);">,</span>
            <br/>
            <span style="color: rgb(85,85,85);">   </span>
            <span class="sObjectK">"clientId"</span>
            <span class="sColon" style="color: rgb(102,102,102);">:</span>
            <span class="sObjectV" style="color: rgb(85,85,85);">"client_12345"</span>
            <span class="sComma" style="color: rgb(102,102,102);">,</span>
            <br/>
            <span style="color: rgb(85,85,85);">   </span>
            <span class="sObjectK">"availableFunds"</span>
            <span class="sColon" style="color: rgb(102,102,102);">:</span>
            <span class="sObjectV" style="color: rgb(85,85,85);">10000.0</span>
            <span class="sComma" style="color: rgb(102,102,102);">,</span>
            <br/>
            <span style="color: rgb(85,85,85);">   </span>
            <span class="sObjectK">"runningProfitAndLoss"</span>
            <span class="sColon" style="color: rgb(102,102,102);">:</span>
            <span class="sObjectV" style="color: rgb(85,85,85);">0.0</span>
            <br/>
            <span class="sBrace structure-1" style="color: rgb(102,102,102);">}</span>
            <br/>
          </span>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">404 NOT FOUND</span>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">"No available client data for clientId=client_ID"</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"Something went wrong when retrieving available funds"</span>
        </p>
      </td>
    </tr>
    <tr>
      <td>
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td>
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">GET /marketData/allMarkets</td>
      <td colspan="1">N/A</td>
      <td colspan="1">
        <p>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">200 OK</span>
        </p>
        <p>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">[ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">{ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"marketId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"market_11111"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"marketName"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"Gold"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"currentPrice"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">354.6</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">}</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">{ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"marketId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"market_22222"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"marketName"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"Silver"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"currentPrice"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">255.04</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">}</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">{ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"marketId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"market_33333"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"marketName"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"Apples"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"currentPrice"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">623</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">}</span>
          <br/>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">]</span>
        </p>
        <p>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"Something went wrong when retrieving all market data"</span>
        </p>
        <p>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">
            <br/>
          </span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">GET /marketData/allPrices</td>
      <td colspan="1">N/A</td>
      <td colspan="1">
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">200 OK</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">{ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"market_11111"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">354.7</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"market_22222"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">255.03</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"market_33333"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">633</span>
          <br/>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">}</span>
        </p>
        <p>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"Something went wrong when retrieving all market prices"</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">
            <br/>
          </span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">GET /openPositions/{clientId}</td>
      <td colspan="1">
        <span>N/A - just send clientId in as path variable </span>
      </td>
      <td colspan="1">
        <p>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">200 OK</span>
        </p>
        <p>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">[ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">{ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"openPositionId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"position_11"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"marketId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"market_11111"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"profitAndLoss"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">40</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"openingPrice"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">346</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">}</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">{ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"openPositionId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"position_12"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"marketId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"market_11111"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"profitAndLoss"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">20</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"openingPrice"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">348</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">}</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">{ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"openPositionId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"position_13"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"marketId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"market_33333"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"profitAndLoss"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">-14.8</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"openingPrice"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">678</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sBrace structure-2" style="color: rgb(102,102,102);">}</span>
          <br/>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">]</span>
        </p>
        <p>
          <br/>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">404 NOT FOUND</span>
        </p>
        <p>
          <br/>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">"No available open positions for clientId=client_12345"</span>
        </p>
        <p>
          <br/>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <br/>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <br/>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"Something went wrong when retrieving client's open positions"</span>
        </p>
        <p>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">
            <br/>
          </span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">POST /openPositions/{clientId}</td>
      <td colspan="1">
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">{ <a/> </span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"marketId"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">"market_11111"</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"buySize"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">1</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"openingPrice"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sObjectV" style="color: rgb(85,85,85);">456</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
          <br/>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">}</span>
        </p>
        <p>
          <br/>
        </p>
      </td>
      <td colspan="1">
        <p>200 OK</p>
        <p>payload/header to include: openPositionId</p>
        <p>or</p>
        <p>400 BAD REQUEST</p>
        <p>payload/header to include: amount client needs to open position or a string saying how much client needs e.g. "Client does not have sufficient funds to open position. Client needs +£400 to open the position."</p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"Something went wrong when creating a new client"</span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">POST /openPositions/{clientId}/{openPositionId}/{closingPrice}</td>
      <td colspan="1">
        <span>N/A - just send clientId, openPositionId and closingPrice as <span>path variable</span>
        </span>
      </td>
      <td colspan="1">
        <p>200 OK - responds with closing profit and loss</p>
        <p>or</p>
        <p>
          <span style="color: rgb(102,102,102);">404 NOT FOUND</span>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">"No open position with id=position_12"</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"Something went wrong when closing open position"</span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
  </tbody>
</table>
