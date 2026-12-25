# Dynamic pricing with HITL (human in the loop)

> By Tomás Ravalli (0trm) · Web page: https://0trm.dev/#dynamic-pricing · Site index: https://0trm.dev/llms.txt

Most football clubs price tickets once before the season and revise them by hand, so a derby sells out in minutes while a cup game leaves seats empty. This engine proposes a price for every match and stadium zone each day, and a club analyst approves or changes it: a human in the loop (HITL). It forecasts sales at each price and keeps the one that earns most, trying only prices the zone has sold at: beyond them the model predicts flat sales. At a European club in 2023, zones the engine priced earned 6% more per match and sold 4% more seats than zones left on the fixed price list, on the club's confidential data.

- Also: [code](https://github.com/0trm/dynamic-pricing)
- See the full version: [Human-in-the-Loop Dynamic Pricing for Football Tickets](/papers/dynamic-pricing.pdf) (case study, PDF)
