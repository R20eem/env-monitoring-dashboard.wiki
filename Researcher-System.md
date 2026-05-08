The researcher dashboard, `frontend/html/researcher.html`, is driven by `frontend/js/researcher.js`, and is fully authentication gated. There are no unauthenticated or farmer-level access possible. At the top of the script, both `userRole` and `jwt_token` are checked in `localStorage`, and any missing or incorrect value results in redirection to `login.html`.
 
The dashboard has Overview, Trend Analysis, Correlations, Data Tables, Advanced, and NASA Integration tabs. To avoid any unnecessary network requests until the relevant tab is actually opened, each tab initialises lazily on first click.
 
Overview calls `GET /api/researcher/dashboard/summary` and `GET /api/researcher/dashboard/data?limit=300` at the same time on page load, storing the results in a global `G` object. It then renders four summary cards: total readings, critical count, warning count, and average pest count, with a doughnut chart that breaks down the four alert types, a site status list, and a 30-day average pest count line chart.
 
Trend Analysis uses the cached dataset to render four Chart.js charts containing multi-line pest trap count series per site, a combined bar or line chart overlaying rainfall against disease-high alert frequency, a temperature trend per site, and a relative humidity trend per site. To avoid making a new API request, the site filter and time range controls trigger a full re-render of all four charts.
 
Correlations were more analytical. Pearson correlation matrix computed temperature, humidity, leaf wetness, and pest count manually, which is useful for spotting specific relationships between environmental factors and a dual-axis line chart overlaying vibration level against pest count. A scatter plot of air temperature against pest trap count, coloured by site. It then overlays vibration level against pest count.
 
There are three sub-tables in Data Tables. Filterable critical-status readings which are drawn from the cached dataset. Site risk ranking tables from outbreak alert frequency. Lastly, a data health table calculating the percentage of missing or non-numeric values per sensor field per site.
 
Advanced renders a heatmap of average pest trap count by day-of-week and hour-of-day. Leaf wetness duration bars show the longest consecutive run of readings with leaf wetness above 0.8 per site, a vibration-vs-pest scatter plot, and a stacked bar chart breaking down each alert type by site.
 
NASA Integration pulls from NASA POWER API. Temperature, solar radiation, precipitation, wind speed, and humidity are pulled directly from the browser. The tab overlays that regional data against local sensor readings, plots degrees across days, and produces a risk table cross referencing sensor status with estimated NDVI. If the API is unreachable, it falls back to synthetic data, so the tab doesn't break.
 
The `GET /api/researcher/dashboard/data/export` provides a filtered sensor dataset as a CSV file the researcher is able to download. Filters for site, status, and date range are available before initiating a download while also ensuring values are valid. `HTTP 400` for rejected unknown status values or wrong dates.