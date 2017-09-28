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
        <p>
          <br/>
        </p>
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
