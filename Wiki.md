<p>
  <strong style="font-size: 20.0px;">Information</strong>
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
        <p>"<span style="color: rgb(106,135,89);">Username=Mike12345 </span>
          <span style="color: rgb(106,135,89);"> is already used. Please create another one</span>"</p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">Something went wrong when creating a new client</span>"</p>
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
          <span style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">No available client data for clientId=client_1</span>"</p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">Something went wrong when retrieving client data</span>"</p>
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
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">Something went wrong when retrieving all market data</span>"</p>
        <p>
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">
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
          <span class="sObjectV" style="color: rgb(85,85,85);">
            <span style="color: rgb(102,102,102);">,</span>
          </span>
        </p>
        <p>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"buySize"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sColon" style="color: rgb(102,102,102);">
            <span style="color: rgb(85,85,85);">1</span>
          </span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
        </p>
        <p>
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
        </p>
        <p>
          <br/>
        </p>
        <p>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"buySize"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sColon">1</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
        </p>
        <p>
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
        </p>
        <p>
          <br/>
        </p>
        <p>
          <span style="color: rgb(85,85,85);">   </span>
          <span style="color: rgb(85,85,85);">   </span>
          <span class="sObjectK">"buySize"</span>
          <span class="sColon" style="color: rgb(102,102,102);">:</span>
          <span class="sColon">1</span>
          <span class="sComma" style="color: rgb(102,102,102);">,</span>
        </p>
        <p>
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
          <span class="sBracket structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">404 NOT FOUND</span>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">No open positions were available for client: client_1</span>
          <span style="color: rgb(102,102,102);">"</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">Something went wrong while getting client positions</span>"</p>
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
        <pre>
          <span style="color: rgb(106,135,89);">"Client: client_1</span>
          <span style="color: rgb(106,135,89);"> lacked sufficient funds to trade"</span>
        </pre>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">Could not open position for clientId: client_1</span>
          <span style="color: rgb(102,102,102);">"</span>
        </p>
        <pre>
          <span style="color: rgb(106,135,89);">"No available price for marketId=market_1"</span>
        </pre>
        <p>"<span style="color: rgb(106,135,89);">No buy size given for open position, so cannot open position."</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">Something went wrong when opening a position</span>
          <span style="color: rgb(102,102,102);">"</span>
        </p>
      </td>
    </tr>
    <tr>
      <td colspan="1">POST /openPositions/{clientId}/{openPositionId}/</td>
      <td colspan="1">
        <span>N/A - just send clientId, openPositionId as <span>path variable</span>
        </span>
      </td>
      <td colspan="1">
        <p>200 OK - responds with closing profit and loss</p>
        <p>or</p>
        <p>
          <span style="color: rgb(102,102,102);">400 BAD REQUEST </span>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">No available price for open position's market.</span>
          <span style="color: rgb(102,102,102);">"</span>
        </p>
        <p>
          <br/>
        </p>
        <p>
          <span style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">Client:client_1 </span>
          <span style="color: rgb(106,135,89);">had no open positions or no positions matching id: position_1</span>
          <span style="color: rgb(102,102,102);">"</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">or</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">500 INTERNAL SERVER ERROR</span>
        </p>
        <p>
          <span class="sBrace structure-1" style="color: rgb(102,102,102);">"</span>
          <span style="color: rgb(106,135,89);">Could not close position:position_1</span>
          <span style="color: rgb(106,135,89);"> for client:client_1</span>
          <span style="color: rgb(102,102,102);">"</span>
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
