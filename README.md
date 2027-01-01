# Chris Izworski

I live on Saginaw Bay, grow vegetables at [Freighter View Farms](https://freighterviewfarms.com/about/) and photograph the birds and ships that pass the garden. I built [Michigan Birding Report](https://michiganbirdingreport.com/chris-izworski) and [Michigan Trout Report](https://michigantroutreport.com/chris-izworski/) to help decide where to spend a morning outdoors.

[Engineering notes](https://izworskic.github.io/) · [About me](https://chrisizworski.com/chris-izworski/) · [LinkedIn](https://www.linkedin.com/in/chris-izworski-15294510)

## Try the Saginaw Bay Field Notebook

Pick two photos of the same spot. Line up a tree or fence post, slide between visits and write down what changed. The browser reads your photos locally. You can print the result or take a text note back into the field.

[Open the notebook](https://izworskic.github.io/saginaw-bay/notebook/) · [See how the photo comparison works](https://github.com/izworskic/izworskic.github.io/blob/main/saginaw-bay/notebook/notebook.js)

## How much did the garden produce?

In August I estimated 16 pounds of Monte Gusto beans. The [last entry in my garden notes](https://freighterviewfarms.com/2026/08/14/monte-gusto-pole-beans-pounds-per-square-foot/) puts the season at 20. That’s 25% above my estimate. How much did I pick on July 26? The [photograph of beans on my kitchen towel](https://chrisizworski.com/chris-izworski-photos/#frame-165) can’t tell you that.

[Try the garden harvest calculator](https://izworskic.github.io/chris-izworski-harvest-calculator/) to add individual pickings, compare the total with your estimate and save a CSV. The [calculation](https://github.com/izworskic/izworskic.github.io/blob/main/chris-izworski-harvest-calculator/harvest.js) uses hundredths of an ounce to add fractional weights.

## What can you tell from the shore?

[![A freighter under a pink sky, with birds on Saginaw Bay near shore](https://chrisizworski.com/assets/garden/chris-izworski-garden-photograph.jpg)](https://chrisizworski.com/chris-izworski-photos/#frame-100)

*Photograph by Chris Izworski on Saginaw Bay, Michigan. [More from the bay](https://izworskic.github.io/saginaw-bay/)*

A boat at the horizon and a line of birds close in can look like neighbors in a photograph. A water level chart can flatten distance in much the same way. The gauge at Essexville can move in a few hours while the monthly average for Michigan and Huron barely changes.

In [Great Lakes Levels](https://greatlakeslevels.org/chris-izworski), I keep the station, time and scale of each reading in view. You can inspect the [station checks](https://github.com/izworskic/great-lakes-levels/blob/main/tests/levels-browser-acceptance.mjs) against the [published project](https://github.com/izworskic/great-lakes-levels).

## Three design decisions you can check in the code

| Question | Approach | Code and tests |
| --- | --- | --- |
| What happens if the photo viewer never starts? | The garden journal uses ordinary image links. The keyboard viewer adds a second way to browse. | [Viewer](https://github.com/izworskic/chrisizworski-com/blob/main/public/assets/farm-photography.js) · [Browser checks](https://github.com/izworskic/chrisizworski-com/blob/main/scripts/garden-photo-browser.cjs) |
| Which crossing has the shorter trip? | A low toll or a short queue tells only part of the story. The comparison keeps eligibility, route time and cost separate. | [Crossing logic](https://github.com/izworskic/chrisizworski-com/blob/main/lib/nyc-crossing/engine.js) · [Reliability tests](https://github.com/izworskic/chrisizworski-com/blob/main/tests/nyc-crossing-mapbox-reliability.test.js) |
| How can a reader check a ship report? | The Gazette keeps dated editions and identifies how its stories are produced. | [Archive](https://gazette.chrisizworski.com/chris-izworski) · [Editorial checks](https://github.com/izworskic/great-lakes-gazette/blob/main/scripts/check-editorial-integrity.mjs) |

## Public projects

| Project | Focus |
| --- | --- |
| [Michigan Outdoors Now](https://michiganoutdoorsnow.chrisizworski.com/) | Compare Michigan day trips by forecast, access and trail conditions. |
| [Traverse City Wine Country](https://tcwine.chrisizworski.com/) | Traverse City and Leelanau winery map and routed day planner. |
| [Great Lakes Levels](https://greatlakeslevels.org/) | Great Lakes water-level dashboard and interpretation using USACE and NOAA data. |
| [Michigan Trout Report](https://michigantroutreport.com/) | Live Michigan trout stream flows, water temperature, weather context, river pages, and access notes. |
| [Michigan Trout Daily](https://daily.michigantroutreport.com/) | Daily Michigan trout river reports built from current stream conditions. |
| [Michigan Birding Report](https://michiganbirdingreport.com/) | Live Michigan bird sightings, county pages, migration context, and species information. |
| [Michigan Birding Daily](https://daily.michiganbirdingreport.com/) | Daily Michigan birding reports built around notable sightings and county-level data. |
| [Great Lakes Gazette](https://gazette.chrisizworski.com/) | Daily Great Lakes maritime news and shipping context. |
| [Perfect Lawn Advisor](https://lawn.chrisizworski.com/) | Location-aware lawn planning using soil, weather, and turfgrass context. |
| [Freighter View Farms](https://freighterviewfarms.com/) | Saginaw Bay gardening, seed saving, heirloom vegetables, and Great Lakes seasons. |

## Field guides

| Guide | Topic |
| --- | --- |
| [How Chris Izworski Reads Michigan Trout Water](https://michigantroutreport.com/how-to-read-michigan-trout-water/) | A practical framework for reading regulations, temperature, flow, weather, season, and river context. |
| [How Chris Izworski Reads Michigan Bird Migration](https://michiganbirdingreport.com/how-to-read-michigan-bird-migration) | A field framework combining BirdCast, eBird, weather, geography, habitat, and observation. |
| [How to Read Great Lakes Water Levels](https://greatlakeslevels.org/how-to-read-great-lakes-water-levels) | Compare the lake-wide reading with a station near shore. Check wind, time and datum. |

## Writing and photography

At [Freighter View Farms](https://freighterviewfarms.com/about/) I grow heirloom tomatoes, save seed and photograph the garden. The [garden album](https://freighterviewfarms.com/photography/) follows a growing season. The [complete photo journal](https://chrisizworski.com/chris-izworski-photos/) includes the ships and birds beyond the beds.

[Field essays on Medium](https://medium.com/@izworski) · [My Great Lakes tools and photography](https://chrisizworski.com/) · [Talks and reporting](https://izworskic.github.io/911/) · [Project directory](https://chrisizworski.com/chris-izworski-works/) · [ORCID](https://orcid.org/0009-0002-7268-6083) · [YouTube](https://www.youtube.com/@izworskic)

## Public safety work

I work in 911 technology at Prepared and previously directed dispatch centers in Bay County and Saginaw County. My [Michigan 911 work](https://izworskic.github.io/911/) includes the examples below.

## Try a 911 call review in Python

A call ends without a transfer. Did the caller get the right answer, hang up or leave us with too little information to tell?

Download [review.py](https://github.com/izworskic/911-ai-resources/blob/main/review.py) and run this in the same directory with Python 3.9 or later. The 100 non-emergency calls are fictional. No packages, recordings or caller details are needed.

```sh
python3 review.py outcomes --total 100 --completed 40 --transferred 40 --disconnected 12 --unknown 8
```

The output shows **60 calls with no confirmed handoff and 40 confirmed completions**. The difference is 12 early disconnects and 8 unknown outcomes. A transfer can be exactly what a caller needed.

[Check the counting rules](https://github.com/izworskic/911-ai-resources#1-how-many-callers-completed-a-task-without-a-handoff) · [See what changes after a second review](https://izworskic.github.io/911/#call-review)

## What did the caller need?

In 2025, Saginaw County reported more calls to 911 than Bay County. Bay reported more calls on its administrative lines. The line tells you where the call arrived. It leaves out the reason someone picked up the phone.

[Compare Michigan 911 call volumes](https://izworskic.github.io/911/michigan-calls/) · [Download the 141 rows](https://izworskic.github.io/911/michigan-calls/michigan-911-2025.csv) · [Check the totals in Python](https://github.com/izworskic/911-ai-resources)

[![Michigan dispatch calls in 2025. Administrative lines accounted for 58.9% in Bay County and 29.1% in Saginaw County.](https://izworskic.github.io/911/michigan-calls/michigan-911-call-mix.png)](https://izworskic.github.io/911/michigan-calls/#numbers)

*Chart by Chris Izworski. Source data from the Michigan State 911 Committee’s [annual report, Appendix A](https://www.michigan.gov/msp/-/media/Project/Websites/msp/911/About-SNC-Page/Annual-Reports/2026-Annual-Report-to-the-Michigan-Legislature.pdf#page=21). Texts are counted separately.*
