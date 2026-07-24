**Required Measure Groups**

1\. **Executive KPI Measures**

Total Engagements = SUM(vw\_ExecutiveDashboard\[TotalEngagements])



Average Engagement Score = AVERAGE(vw\_ExecutiveDashboard\[AvgEngagementScore])



Total Likes = SUM(vw\_ExecutiveDashboard\[TotalLikes])



Total Comments = SUM(vw\_ExecutiveDashboard\[TotalComments])



Total Retweets = SUM(vw\_ExecutiveDashboard\[TotalRetweets])



Total Posts = SUM(vw\_ExecutiveDashboard\[TotalPosts])



2\. **Time Intelligence Measures**

Total Engagements (Time) =  SUM(vw\_timeseries\[TotalEngagements])



Engagement 30D Avg = CALCULATE(\[Total Engagements],DATESINPERIOD(DimDate\[FullDate],MAX(DimDate\[FullDate]),-30,DAY))



Engagement Change % = DIVIDE(\[Engagement Today] - \[Engagement Yesterday],\[Engagement Yesterday],0)



Engagements 7D Avg =



CALCULATE(

&#x20;   \[Total Engagements (Time)],

&#x20;   DATESINPERIOD(

&#x20;       DimDate\[FullDate],

&#x20;       MAX(DimDate\[FullDate]),

&#x20;       -7,

&#x20;       DAY

&#x20;   )

) / 7



3\. **Ranking \& Top N Measures**

Token Engagement Rank =

RANKX(

&#x20;   ALL(vw\_ExecutiveDashboard\[CurrencySymbol]),

&#x20;   \[Total Engagements],

&#x20;   ,

&#x20;   DESC,

&#x20;   Dense

)



Engagement Rank = 

RANKX(

&#x20;   ALL(DimCurrency\[Symbol]),

&#x20;   \[Total Engagements],

&#x20;   ,

&#x20;   DESC,

&#x20;   Dense

)



4\. **Helper / Formatting Measures**

Platform Avg Engagement Score = 

AVERAGE(vw\_socialanalytics\[AvgEngagementScore])



Platform Engagement Share % = 

DIVIDE(

&#x20;   \[Engagement by Platform],

&#x20;   CALCULATE(

&#x20;       \[Engagement by Platform],

&#x20;       ALL(vw\_socialanalytics\[PlatformName])

&#x20;   ),

&#x20;   0

)

