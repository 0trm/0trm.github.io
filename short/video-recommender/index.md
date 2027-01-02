# Video recommender

> By Tomás Ravalli (0trm) · Web page: https://0trm.dev/#video-recommender · Site index: https://0trm.dev/llms.txt

A recommender for the highlights, interviews and behind-the-scenes videos in FC Barcelona's app. In early 2021 the app ran Amazon Personalize, a ready-made recommender service, and 30% of the views it drove lasted past 30% of the video. In 2022 I led a project with a club team, adding a second stage: a LightGBM ranker, a tree model, reorders Personalize's top 200 plus popular and fresh videos from the last 48 hours by content, freshness and match-day context. New fans get what is popular in their country. In a three-week A/B test on half the app's users, average watch time rose 14% over Personalize alone and views per session 9%. The club allows relative figures only; these are point estimates.
