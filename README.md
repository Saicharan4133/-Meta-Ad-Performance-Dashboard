*****1. About the Project*****

This is a Meta Ad Performance Dashboard built using Power BI Desktop
The dashboard tracks Meta advertising campaigns running on Facebook and Instagram
Data spans across 4 months — May, June, July, and August
It is a single-page, fully interactive report — meaning everything is on one screen and updates live based on filters
Built for marketing managers and business stakeholders who need quick, clear answers about ad performance
The data is pulled from 5 tables — ad_events, ads, campaigns, users, and a special Parameter table
All these tables are connected to each other through relationships, forming a proper data model


**2. Key Insights**

Overall Numbers (across all months):

Total Impressions — 73.2K (how many times ads were shown)
Total Clicks — 8.8K with a CTR of 11.95% (click-through rate — quite healthy)
Total Engagements — 10.1K with an Engagement Rate of 13.79%
Total Purchases — 455 with a Purchase Rate of 0.62%
Conversion Rate — 5.20%
Total Budget Spent — 2.19M with an Average Budget of 50K per campaign

**3. Business Problem**

The business was spending the same budget (avg. 50K/month) every single month
Impressions, clicks, and engagements were still coming in during August
But the final step — actual purchases — collapsed on both Facebook and Instagram
This is called a "conversion funnel breakdown" — the awareness and interest stages worked, but the buying stage failed
The business did not know why this was happening or which platform, age group, or ad type was responsible
Without a proper dashboard, this kind of drop would go unnoticed until significant budget is wasted
The core question was — "Why are people engaging but not buying in August?"


**4. Reason (Root Causes of the Drop)**

a) Massive Drop in Clicks:

Clicks fell from 6.9K (July) to 1.6K (August) — fewer people even reached the purchase page
Less traffic to the landing page directly means fewer purchases

b) Ad Fatigue:

The same ad creatives (Image, Carousel, Stories, Video) were running for months
By August, the target audience had already seen these ads multiple times
People start ignoring ads they've seen too often — this is called ad fatigue

5. Solution (What Should Be Done)
a) Refresh Ad Creatives:

Replace old Image and Carousel ads with new visuals, new copy, and new offers
Fresh creatives break ad fatigue and re-attract the audience's attention

b) Retarget Warm Audiences:

People who clicked but didn't purchase in July should be retargeted in August
Show them a discount, urgency message, or reminder — they already showed interest once
The dashboard confirms clicks were healthy → these clickers are a goldmine for retargeting

c) Expand the Target Audience:

Try targeting the 35–44 age group as well — they show decent engagement in the charts
Test new audience combinations to bring in fresh users who haven't seen the ads before

d) Introduce Time-Limited Offers:

Since engagement is still decent in August, push offers or deals during peak hours
Urgency-based messaging (e.g., "Offer ends today") can convert engaged users into buyers


**6. Concepts Used**

a) Data Modeling:

5 tables connected through relationships — ad_events, ads, campaigns, users, Parameter
Proper star schema structure so all tables talk to each other correctly

b) DAX Measures:

Custom formulas created for — CTR, Engagement Rate, Purchase Rate, Conversion Rate, Total Budget, Average Budget
These are not raw columns — they are calculated on the fly based on filters selected

c) Field Parameters (Advanced Feature):

A special Parameter table was created that lets the user switch the metric (Impressions → Clicks → Purchases → Engagements etc.) from a single dropdown
When you change the parameter, all 8 visuals on the page update automatically — this is the most powerful and advanced feature in this project

d) KPI Cards:

12 KPI cards placed at the top of the dashboard
Each card shows one key metric — gives an instant snapshot of performance without scrolling

e) Charts and Visuals Used:

Donut Chart — shows gender split for the selected metric
Clustered Bar Chart — shows age group performance comparison
Map Visual — shows which countries had the most activity
Matrix / Calendar Table — Week Number × Day-of-week view to find weekly patterns
Stacked Bar Chart — compares ad types (Carousel, Image, Stories, Video) week by week
Line / Area Chart — shows hourly trends to identify peak activity times

f) Slicers and Filters:

Platform Slicer — switch between Facebook and Instagram
Month Slicer — filter by May, June, July, or August
Parameter Dropdown — switch the metric shown across all visuals

g) Dashboard Design:

Meta blue gradient color theme used throughout
Official Facebook, Instagram, and Meta logos used as design elements
12 different colored KPI cards for easy visual scanning
Clean, professional, single-page layout — nothing feels cluttered

<img width="1361" height="745" alt="meta" src="https://github.com/user-attachments/assets/28ebb42b-29b1-4755-b5d5-6f1702a881c7" />

