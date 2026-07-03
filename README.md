# Where To Post - Reddit Subreddit Finder (n8n Workflow)

This is a free n8n workflow I built because checking subreddit rules manually is a massive pain in the ass. If you want to know where you are actually allowed to post without getting flagged for karma or account age restrictions, this does the heavy lifting for you. 

## What it actually does
You enter your niche and Reddit username into a web form, and the machine:
1. Searches the Reddit directory via Apify for subreddits matching your niche.
2. Pulls the official rules for each of those subreddits.
3. Scrapes AutoMod comment history (via pullpush and ScraperAPI) to find hidden karma/age requirements that mods hide from the public rules.
4. Classifies each sub into **ELIGIBLE**, **NEEDS_VERIFICATION**, or **AVOID**.
5. Sends you a Telegram message with the final research report.

## What it DOES NOT do
It does not post anything to Reddit for you. There is zero ban risk because this tool is completely read-only. It just tells you where it's safe to post.

## What you need to run it
You need to bring your own API keys for this (the free tiers are fine):
* **n8n Desktop** (Free)
* **Apify Account** (Free tier) - Handles the Reddit scraping.
* **ScraperAPI Account** (Free tier) - Bypasses Cloudflare to scrape AutoMod data.
* **Telegram Bot** (Free) - Takes 5 minutes to make via @BotFather so the workflow can message you.

## How to set it up
1. Download the `WhereToPost (1).json` file from this repository.
2. Open your n8n workspace, click the `...` in the top right, and select **Import from File**.
3. **IMPORTANT:** Because this is a template, the nodes currently have placeholder credential IDs. You need to open the Apify, ScraperAPI, and Telegram nodes, change the Authentication dropdown, and select/create your *own* credentials so it uses your API keys. 
4. Hit **Execute Workflow** and fill out the form!

## Known Bugs / Reality Check
Full transparency: I built this while fighting with rate limits and AI agents that hallucinated a bit. 
* **The Karma Check:** The "Classify Sub" node has logic to compare the subreddit's karma requirements against your personal Reddit karma. However, the node that actually fetches your personal karma is missing. Because of this, the strict karma comparison is currently dead code. 
* **The Good News:** The workflow *still completely works*. It successfully categorizes the subreddits based on their rules and AutoMod history (ELIGIBLE/NEEDS_VERIFICATION/AVOID), it just won't auto-disqualify you based on your specific karma number. 

If you use this and find a way to make it better, feel free to fork it or let me know.
