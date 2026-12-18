# Value-based bidding

> By Tomás Ravalli (0trm) · Web page: https://0trm.dev/#value-based-bidding · Site index: https://0trm.dev/llms.txt

Google's ad platforms can bid by value: more for a visitor whose actions are worth more. A global food company's brand teams set those values by hand: at one brand, 13 for a newsletter sign-up and 1 for half a minute on a page. From the company's side, with WPP and Google Cloud, I built an XGBoost classifier that predicts how likely a visitor taking an action is to reach a goal, such as signing up; that probability becomes the action's value, refreshed quarterly. In a geo-experiment for one brand in the UK, regions where campaigns bid on the model's values got 16% more conversions than regions where they did not. One experiment in one market gives one number.

- See the full version: [Value-Based Bidding at a Global Food Company](/articles/value-based-bidding/) (case study)
