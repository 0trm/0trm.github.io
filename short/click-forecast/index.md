# Click forecast

> By Tomás Ravalli (0trm) · Web page: https://0trm.dev/#click-forecast · Site index: https://0trm.dev/llms.txt

An online agency directory sells sponsors a monthly package of clicks, and sales places their cards by hand, with no number for what a position will send. I built a forecast that gives one: for every page and position, the clicks in the next 28 days, with a range. A rule, the page's recent clicks times the position's usual share, went live first. On five validation weeks, boosted trees, many small decision trees, missed busy slots by 2.90 clicks to the rule's 4.04. On the first untouched test window, after clicks halved in late October, the gap shrank to 0.46, with an interval that includes no gain. A newer read puts the forecast's error at 15%, against the rule's 23%.
