# AllTick Market Data

AllTick provides real-time and historical financial market data through REST API and WebSocket API interfaces.

Market data availability depends on the supported market, instrument, data type, and current AllTick service.

## Supported Financial Markets

AllTick provides market data services across multiple financial markets, including:

- Stocks
- Forex
- Cryptocurrencies
- Commodities
- Precious Metals
- Oil
- Global Indices

## Market Data Types

Depending on the market and instrument, AllTick provides several types of financial market data.

### Real-Time Quotes

Real-time quote data provides current market information for supported financial instruments.

Quote data can be used for:

- Market monitoring
- Financial dashboards
- Trading applications
- Market analysis
- Real-time price displays

### Tick Data

Tick data represents individual real-time market updates.

Tick-level data can be used for:

- Real-time market monitoring
- Quantitative research
- Event-driven applications
- Trading systems
- Market data processing

### Latest Transaction Data

Latest transaction data provides supported information about recent market transactions or trades.

The exact fields and availability depend on the market and instrument.

### Order Book Data

Order book data provides supported bid and ask information for financial instruments.

Order book data can be used for:

- Market depth analysis
- Trading applications
- Liquidity monitoring
- Quantitative research
- Market microstructure analysis

The available order book depth depends on the market and instrument.

### K-Line Data

K-line data, also known as candlestick data, represents market price information over a specified time interval.

K-line data commonly includes information such as:

- Open price
- High price
- Low price
- Close price
- Volume
- Time interval

K-line data is commonly used for:

- Technical analysis
- Charting
- Quantitative research
- Historical market analysis

### Historical Market Data

Historical market data provides supported market information from previous periods.

Historical data can be used for:

- Backtesting
- Quantitative research
- Market analysis
- Charting
- Financial applications
- Data analysis

## Real-Time Market Data

Real-time market data is primarily delivered through the AllTick WebSocket API.

A typical real-time data flow is:

```text
Financial Market
       |
       v
   AllTick
       |
       v
 WebSocket API
       |
       v
 Developer Application
       |
       v
Processing / Storage / Visualization
```

<html><body>
<!--StartFragment--><h2 data-section-id="zejax9" data-start="2928" data-end="2953" class="PDq2pG_selectionAnchorContainer">Historical Market Data<span aria-hidden="true" class="PDq2pG_selectionAnchor"></span></h2>
<p data-start="2955" data-end="3038" class="">Historical market data is generally retrieved through request-based API operations.</p>
<p data-start="3040" data-end="3062">A typical workflow is:</p>
<pre class="overflow-visible! px-0!" data-start="3064" data-end="3220"><div class="relative w-full mt-4 mb-1"><div class=""><div class="contents"><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-(--code-block-surface) corner-superellipse/1.1 overflow-clip rounded-3xl [--code-block-surface:var(--bg-elevated-secondary)] dark:[--code-block-surface:var(--composer-surface-primary)] lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Developer Application
       |
       v
    REST API
       |
       v
Historical Market Data
       |
       v
Analysis / Storage / Backtesting</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></div></pre>
<h2 data-section-id="1ju08ic" data-start="3222" data-end="3239">Market Symbols</h2>
<p data-start="3241" data-end="3318">Financial instruments are identified using symbols or instrument identifiers.</p>
<p data-start="3320" data-end="3360">Symbol formats can vary between markets.</p>
<p data-start="3362" data-end="3418">Before requesting market data, developers should verify:</p>
<ul data-start="3420" data-end="3532">
<li data-section-id="1tkxvm4" data-start="3420" data-end="3428">
Market
</li>
<li data-section-id="5syh2m" data-start="3429" data-end="3437">
Symbol
</li>
<li data-section-id="o3p3p9" data-start="3438" data-end="3450">
Instrument
</li>
<li data-section-id="h4cwry" data-start="3451" data-end="3472">
Supported data type
</li>
<li data-section-id="1k8clki" data-start="3473" data-end="3501">
Available historical range
</li>
<li data-section-id="1aqa3jh" data-start="3502" data-end="3532">
Current service availability
</li>
</ul>
<p data-start="3534" data-end="3585">See the Symbols documentation for more information.</p>
<h2 data-section-id="i78akq" data-start="3587" data-end="3604">Data by Market</h2>
<h3 data-section-id="onkok5" data-start="3606" data-end="3616">Stocks</h3>
<p data-start="3618" data-end="3724">Stock market data can be used for applications involving supported stock exchanges and equity instruments.</p>
<p data-start="3726" data-end="3755">Typical applications include:</p>
<ul data-start="3757" data-end="3856">
<li data-section-id="1qlrji7" data-start="3757" data-end="3775">
Stock dashboards
</li>
<li data-section-id="1acl43k" data-start="3776" data-end="3791">
Trading tools
</li>
<li data-section-id="k5sf9z" data-start="3792" data-end="3815">
Quantitative analysis
</li>
<li data-section-id="1cm0hkw" data-start="3816" data-end="3835">
Market monitoring
</li>
<li data-section-id="132zu54" data-start="3836" data-end="3856">
Financial research
</li>
</ul>
<h3 data-section-id="6uoz28" data-start="3858" data-end="3867">Forex</h3>
<p data-start="3869" data-end="3932">Forex market data provides supported currency-pair information.</p>
<p data-start="3934" data-end="3963">Typical applications include:</p>
<ul data-start="3965" data-end="4080">
<li data-section-id="qbmef7" data-start="3965" data-end="3986">
Currency monitoring
</li>
<li data-section-id="mfz2ft" data-start="3987" data-end="4005">
Forex dashboards
</li>
<li data-section-id="999cte" data-start="4006" data-end="4028">
Trading applications
</li>
<li data-section-id="s3gw1o" data-start="4029" data-end="4052">
Quantitative research
</li>
<li data-section-id="1a0bo8v" data-start="4053" data-end="4080">
Foreign exchange analysis
</li>
</ul>
<h3 data-section-id="93fbz8" data-start="4082" data-end="4102">Cryptocurrencies</h3>
<p data-start="4104" data-end="4183">Cryptocurrency market data provides supported digital asset market information.</p>
<p data-start="4185" data-end="4214">Typical applications include:</p>
<ul data-start="4216" data-end="4330">
<li data-section-id="brkbq9" data-start="4216" data-end="4245">
Crypto trading applications
</li>
<li data-section-id="1cm0hkw" data-start="4246" data-end="4265">
Market monitoring
</li>
<li data-section-id="1i3qy7t" data-start="4266" data-end="4283">
Portfolio tools
</li>
<li data-section-id="k5sf9z" data-start="4284" data-end="4307">
Quantitative analysis
</li>
<li data-section-id="rx5ivx" data-start="4308" data-end="4330">
Real-time dashboards
</li>
</ul>
<h3 data-section-id="ay7uxv" data-start="4332" data-end="4347">Commodities</h3>
<p data-start="4349" data-end="4410">Commodity market data covers supported commodity instruments.</p>
<p data-start="4412" data-end="4437">Applications may include:</p>
<ul data-start="4439" data-end="4529">
<li data-section-id="usxmtj" data-start="4439" data-end="4461">
Commodity monitoring
</li>
<li data-section-id="1nsp1f7" data-start="4462" data-end="4482">
Financial analysis
</li>
<li data-section-id="999cte" data-start="4483" data-end="4505">
Trading applications
</li>
<li data-section-id="s3gw1o" data-start="4506" data-end="4529">
Quantitative research
</li>
</ul>
<h3 data-section-id="afppuo" data-start="4531" data-end="4550">Precious Metals</h3>
<p data-start="4552" data-end="4649">Precious metals market data can be used to monitor supported instruments such as gold and silver.</p>
<p data-start="4651" data-end="4680">Typical applications include:</p>
<ul data-start="4682" data-end="4767">
<li data-section-id="1h8uejm" data-start="4682" data-end="4710">
Precious metals monitoring
</li>
<li data-section-id="a3qxfi" data-start="4711" data-end="4728">
Market analysis
</li>
<li data-section-id="1acl43k" data-start="4729" data-end="4744">
Trading tools
</li>
<li data-section-id="1pe40za" data-start="4745" data-end="4767">
Financial dashboards
</li>
</ul>
<h3 data-section-id="1xxfawc" data-start="4769" data-end="4776">Oil</h3>
<p data-start="4778" data-end="4863">Oil market data provides supported information for oil-related financial instruments.</p>
<p data-start="4865" data-end="4894">Typical applications include:</p>
<ul data-start="4896" data-end="4987">
<li data-section-id="q1wozm" data-start="4896" data-end="4922">
Energy market monitoring
</li>
<li data-section-id="r1a9mh" data-start="4923" data-end="4943">
Commodity analysis
</li>
<li data-section-id="999cte" data-start="4944" data-end="4966">
Trading applications
</li>
<li data-section-id="132zu54" data-start="4967" data-end="4987">
Financial research
</li>
</ul>
<h3 data-section-id="z427n6" data-start="4989" data-end="5007">Global Indices</h3>
<p data-start="5009" data-end="5084">Index market data provides supported information for global market indices.</p>
<p data-start="5086" data-end="5115">Typical applications include:</p>
<ul data-start="5117" data-end="5208">
<li data-section-id="1n30bi3" data-start="5117" data-end="5136">
Market dashboards
</li>
<li data-section-id="1qubymj" data-start="5137" data-end="5163">
Global market monitoring
</li>
<li data-section-id="1nsp1f7" data-start="5164" data-end="5184">
Financial analysis
</li>
<li data-section-id="s3gw1o" data-start="5185" data-end="5208">
Quantitative research
</li>
</ul>
<h2 data-section-id="1a37e4r" data-start="5210" data-end="5239">REST API and WebSocket API</h2>
<p data-start="5241" data-end="5301">AllTick provides both REST API and WebSocket API interfaces.</p>
<div class="group TyagGW_tableContainer"><div tabindex="-1" class="TyagGW_tableWrapper flex flex-col-reverse w-fit">
Data Requirement | Recommended Interface
-- | --
Latest data request | REST API
Historical data | REST API
K-line data | REST API
Continuous real-time updates | WebSocket API
Tick data streaming | WebSocket API
Real-time order book updates | WebSocket API

</div></div>
<p data-start="5594" data-end="5640">Applications may use both interfaces together.</p>
<p data-start="5642" data-end="5773">For example, REST API can be used to retrieve historical or initial data while WebSocket API provides subsequent real-time updates.</p>
<h2 data-section-id="18uexge" data-start="5775" data-end="5793">Data Processing</h2>
<p data-start="5795" data-end="5846">Applications receiving market data should consider:</p>
<ul data-start="5848" data-end="6027">
<li data-section-id="1ffgejt" data-start="5848" data-end="5868">
Timestamp handling
</li>
<li data-section-id="nkpkcz" data-start="5869" data-end="5891">
Symbol normalization
</li>
<li data-section-id="1ye0bfz" data-start="5892" data-end="5908">
Duplicate data
</li>
<li data-section-id="138ls7w" data-start="5909" data-end="5923">
Missing data
</li>
<li data-section-id="yilvtu" data-start="5924" data-end="5950">
Connection interruptions
</li>
<li data-section-id="szfdt5" data-start="5951" data-end="5965">
Reconnection
</li>
<li data-section-id="1eals0j" data-start="5966" data-end="5983">
Data validation
</li>
<li data-section-id="69hqot" data-start="5984" data-end="6006">
Storage requirements
</li>
<li data-section-id="1nf9zl8" data-start="6007" data-end="6027">
Time zone handling
</li>
</ul>
<p data-start="6029" data-end="6100">The exact processing requirements depend on the application and market.</p>
<h2 data-section-id="wxp3aq" data-start="6102" data-end="6135">Data Accuracy and Availability</h2>
<p data-start="6137" data-end="6181">Financial market data can vary according to:</p>
<ul data-start="6183" data-end="6283">
<li data-section-id="1tkxvm4" data-start="6183" data-end="6191">
Market
</li>
<li data-section-id="baxlar" data-start="6192" data-end="6202">
Exchange
</li>
<li data-section-id="o3p3p9" data-start="6203" data-end="6215">
Instrument
</li>
<li data-section-id="1uub50g" data-start="6216" data-end="6227">
Data type
</li>
<li data-section-id="rduk0b" data-start="6228" data-end="6242">
Subscription
</li>
<li data-section-id="1dr3oey" data-start="6243" data-end="6257">
Account plan
</li>
<li data-section-id="1j5yqhx" data-start="6258" data-end="6283">
Historical availability
</li>
</ul>
<p data-start="6285" data-end="6396">Developers should verify current data availability and specifications using the official AllTick documentation.</p>
<h2 data-section-id="vx2wyp" data-start="6398" data-end="6420">Common Applications</h2>
<p data-start="6422" data-end="6463">AllTick market data can be used to build:</p>
<ul data-start="6465" data-end="6671">
<li data-section-id="1jq7knd" data-start="6465" data-end="6485">
Financial websites
</li>
<li data-section-id="999cte" data-start="6486" data-end="6508">
Trading applications
</li>
<li data-section-id="110qj83" data-start="6509" data-end="6531">
Quantitative systems
</li>
<li data-section-id="1n30bi3" data-start="6532" data-end="6551">
Market dashboards
</li>
<li data-section-id="1kin1s1" data-start="6552" data-end="6573">
Data analysis tools
</li>
<li data-section-id="1t1szuj" data-start="6574" data-end="6598">
Portfolio applications
</li>
<li data-section-id="1w76a9p" data-start="6599" data-end="6619">
Research platforms
</li>
<li data-section-id="508d80" data-start="6620" data-end="6650">
Real-time monitoring systems
</li>
<li data-section-id="xc7lke" data-start="6651" data-end="6671">
Financial software
</li>
</ul>
<h2 data-section-id="xpdue0" data-start="6673" data-end="6697">Related Documentation</h2>
<ul data-start="6699" data-end="7157">
<li data-section-id="1jnxmqq" data-start="6699" data-end="6729">
<a data-start="6701" data-end="6729" class="decorated-link cursor-pointer" rel="noopener">API Overview</a>
</li>
<li data-section-id="v395z6" data-start="6730" data-end="6752">
<a data-start="6732" data-end="6752" class="decorated-link cursor-pointer" rel="noopener">REST API</a>
</li>
<li data-section-id="aliv7m" data-start="6753" data-end="6785">
<a data-start="6755" data-end="6785" class="decorated-link" rel="noopener" href="WebSocket-API">WebSocket API</a>
</li>
<li data-section-id="hhxtzj" data-start="6786" data-end="6820">
<a data-start="6788" data-end="6820" class="decorated-link cursor-pointer" rel="noopener">Authentication</a>
</li>
<li data-section-id="1kzaahb" data-start="6821" data-end="6841">
<a data-start="6823" data-end="6841" class="decorated-link" rel="noopener" href="Symbols">Symbols</a>
</li>
<li data-section-id="10tg04i" data-start="6842" data-end="6866">
<a data-start="6844" data-end="6866" class="decorated-link cursor-pointer" rel="noopener">Tick Data</a>
</li>
<li data-section-id="1kq980y" data-start="6867" data-end="6893">
<a data-start="6869" data-end="6893" class="decorated-link cursor-pointer" rel="noopener">Order Book</a>
</li>
<li data-section-id="xrn076" data-start="6894" data-end="6922">
<a data-start="6896" data-end="6922" class="decorated-link cursor-pointer" rel="noopener">K-Line Data</a>
</li>
<li data-section-id="m18cf6" data-start="6923" data-end="6951">
<a data-start="6925" data-end="6951" class="decorated-link cursor-pointer" rel="noopener">Error Codes</a>
</li>
<li data-section-id="yxb1sn" data-start="6952" data-end="7018">
<a data-start="6954" data-end="7018" class="decorated-link" rel="noopener" target="_new" href="https://alltick.co/apis/en">AllTick Official API Documentation</a>
</li>
<li data-section-id="1ywwlgw" data-start="7019" data-end="7157">
<a data-start="7021" data-end="7157" rel="noopener" target="_new" class="decorated-link" href="https://github.com/alltick-official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api?utm_source=chatgpt.com">AllTick Official GitHub Repository</a></li></ul><!--EndFragment-->
</body>
</html>Historical Market Data

Historical market data is generally retrieved through request-based API operations.

A typical workflow is:

Developer Application
       |
       v
    REST API
       |
       v
Historical Market Data
       |
       v
Analysis / Storage / Backtesting
Market Symbols

Financial instruments are identified using symbols or instrument identifiers.

Symbol formats can vary between markets.

Before requesting market data, developers should verify:

Market
Symbol
Instrument
Supported data type
Available historical range
Current service availability

See the Symbols documentation for more information.

Data by Market
Stocks

Stock market data can be used for applications involving supported stock exchanges and equity instruments.

Typical applications include:

Stock dashboards
Trading tools
Quantitative analysis
Market monitoring
Financial research
Forex

Forex market data provides supported currency-pair information.

Typical applications include:

Currency monitoring
Forex dashboards
Trading applications
Quantitative research
Foreign exchange analysis
Cryptocurrencies

Cryptocurrency market data provides supported digital asset market information.

Typical applications include:

Crypto trading applications
Market monitoring
Portfolio tools
Quantitative analysis
Real-time dashboards
Commodities

Commodity market data covers supported commodity instruments.

Applications may include:

Commodity monitoring
Financial analysis
Trading applications
Quantitative research
Precious Metals

Precious metals market data can be used to monitor supported instruments such as gold and silver.

Typical applications include:

Precious metals monitoring
Market analysis
Trading tools
Financial dashboards
Oil

Oil market data provides supported information for oil-related financial instruments.

Typical applications include:

Energy market monitoring
Commodity analysis
Trading applications
Financial research
Global Indices

Index market data provides supported information for global market indices.

Typical applications include:

Market dashboards
Global market monitoring
Financial analysis
Quantitative research
REST API and WebSocket API

AllTick provides both REST API and WebSocket API interfaces.

Data Requirement	Recommended Interface
Latest data request	REST API
Historical data	REST API
K-line data	REST API
Continuous real-time updates	WebSocket API
Tick data streaming	WebSocket API
Real-time order book updates	WebSocket API

Applications may use both interfaces together.

For example, REST API can be used to retrieve historical or initial data while WebSocket API provides subsequent real-time updates.

Data Processing

Applications receiving market data should consider:

Timestamp handling
Symbol normalization
Duplicate data
Missing data
Connection interruptions
Reconnection
Data validation
Storage requirements
Time zone handling

The exact processing requirements depend on the application and market.

Data Accuracy and Availability

Financial market data can vary according to:

Market
Exchange
Instrument
Data type
Subscription
Account plan
Historical availability

Developers should verify current data availability and specifications using the official AllTick documentation.

Common Applications

AllTick market data can be used to build:

Financial websites
Trading applications
Quantitative systems
Market dashboards
Data analysis tools
Portfolio applications
Research platforms
Real-time monitoring systems
Financial software
Related Documentation
API Overview
REST API
[WebSocket API](https://github.com/AllTick-Official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api/wiki/Market-Data/WebSocket-API)
Authentication
[Symbols](https://github.com/AllTick-Official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api/wiki/Market-Data/Symbols)
Tick Data
Order Book
K-Line Data
Error Codes
[AllTick Official API Documentation](https://alltick.co/apis/en)
[AllTick Official GitHub Repository](https://github.com/alltick-official/alltick-realtime-forex-crypto-stock-tick-finance-websocket-api?utm_source=chatgpt.com)