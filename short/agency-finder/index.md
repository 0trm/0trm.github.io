# LLM agency finder

> By Tomás Ravalli (0trm) · Web page: https://0trm.dev/#agency-finder · Site index: https://0trm.dev/llms.txt

An online agency directory wanted visitors to describe a project in one sentence and get agencies back. A first prototype had a language model answer from memory and, on 300 real requests, linked 41 agencies the directory does not list. In the finder I built, the model only turns the visitor's words into a structured search over the live catalog, joined by a search by meaning (vector search), and code builds every card, only for agencies a search returned, so it cannot invent one. Its filters-only first version put 93% of its picks in the right service and place, on the 300 requests it was tuned on. The finder won its live A/B test: +12% clicks to agencies (p<0.05).
