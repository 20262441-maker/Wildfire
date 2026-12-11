# Design Notes: Wildfire Awareness

## 1. Target audience

My site is for students and young adults, about 18 to 25 years old, who want to learn the basics about wildfires. Most of them use smartphones and often have slow mobile data, so the pages need to be light and easy to read on a small screen. Their knowledge ranges from none to some, so I used short sections and plain words.

## 2. Persuasive goal

**Goal:** I want visitors to learn five simple habits that prevent human-caused wildfires and to get ready with a safety checklist.

**Persuasive elements used:**

1. **Benefit statement** on the first screen of the Home page: visitors learn how to help protect their home, their family's health, and nearby forests and wildlife.
2. **Call-to-action buttons** with clear wording, such as "Start the 5-step guide" and "Get the safety checklist," on every page.
3. **Step-by-step guide:** the 5-step prevention guide on the Prevention page.
4. **Checklist:** the wildfire-ready checklist on the Safety page.
5. **"Did You Know?" facts** with sources, which show why the topic matters.
6. **A chart** showing that nearly 85% of US wildland fires are caused by people, which shows that individual choices matter.

## 3. Accessibility self-check

| Principle | Page / element | Barrier I found | Fix I made |
| --- | --- | --- | --- |
| Perceivable | Navigation menu, all pages | On hover the red link text on the dark red bar had a contrast ratio of only 2.2:1, and some text was 13 to 14px. | Hover text is now white (8.9:1), and body text is at least 16px. Images have alt text, and the chart has a table with the same data. |
| Operable | Links and buttons in the cards and form | Only the menu had a visible focus outline, so keyboard users could not see where they were in other parts of the page. | Added a strong outline to every link, button, and form field, and added a "Skip to main content" link on every page. |
| Understandable | Contact form | A browser's pop-up error message disappears quickly and is easy to miss. | Every field has a label, a hint that stays visible, and written error text that appears when an entry is wrong. The error is not shown by color alone. |
| Robust | All pages | My first pages had HTML mistakes, such as `</br>` tags and extra `</div>` closers. | I rebuilt every page from one shared layout and checked that every tag opens and closes correctly. |

## 4. Two design trade-offs

1. **Small drawn images instead of photos.**
   - *What I chose:* I drew original SVG images, each only a few kilobytes.
   - *What I gave up:* The realistic, dramatic look of wildfire photos.
   - *Why:* Many of my users have slow mobile data, so small files load faster. It also means there are no photo copyright problems.
2. **A small, lower-quality video file.**
   - *What I chose:* I compressed one video to 360p, and the other two videos are YouTube embeds.
   - *What I gave up:* Sharp HD quality for the video I host myself.
   - *Why:* A smaller file loads faster on mobile data and fits within GitHub's upload limit, so more people can actually watch it.

## 5. Ethical consideration

I wanted my site to be honest and to collect no data. Every fact lists its source, and the chart says that its data is from the United States (2000 to 2017) and that the natural share is calculated as 100% minus 85%. The contact form does not send or save anything, and a required checkbox tells visitors this before they continue. I used no fake testimonials or pressure tactics, and my calls to action only invite visitors to learn.

## 6. Credits

**Text and facts (written in my own words from these sources):**

- NASA Earthdata, "Wildfires." https://www.earthdata.nasa.gov/topics/human-dimensions/wildfires
- Wildfire Safety Systems, "What Causes Wildfires." https://www.wildfiresafetysystems.com/resources/what-causes-wildfires
- National Park Service, "Wildfire Causes and Evaluations" (chart data). https://www.nps.gov/articles/wildfire-causes-and-evaluation.htm
- World Health Organization, "Wildfires." https://www.who.int/health-topics/wildfires
- World Health Organization, "Wildfires and health." https://www.who.int/news-room/fact-sheets/detail/wildfires-and-health
- NC State College of Natural Resources, "How do wildfires impact the environment?" (2025). https://cnr.ncsu.edu/news/2025/02/how-do-wildfires-impact-the-environment/
- National Geographic Education, "Wildfires" and "The Ecological Benefits of Fire." https://education.nationalgeographic.org/resource/wildfires/
- Ready.gov, "Wildfires." https://www.ready.gov/wildfires
- CDC, "Safety Guidelines for Wildfires and Wildfire Smoke." https://www.cdc.gov/wildfires/safety/how-to-safely-stay-safe-during-a-wildfire.html
- National Geographic, "Wildfire safety tips." https://www.nationalgeographic.com/environment/article/wildfire-safety-tips
- AirNow (US EPA), Air Quality Index colors. https://www.airnow.gov/

**Images:** All six drawings in `images/` (the fire triangle, fire spread, clear space, campfire steps, air quality scale, and go-bag), the flame icon, and the header are original SVG drawings made for this site (drawn with Claude's help). The air quality scale redraws the standard US EPA color scale. The header background `images/header.svg` is also my own original drawing (hills and flames in the site's ember colors), so no outside image is used.

**Video and audio:**

- "Wildfires 101," National Geographic (hosted in `media/wildfires-101.mp4`, compressed).
- "CNN Explains: Wildfires," CNN, embedded from YouTube.
- "How to Survive a Wildfire," embedded from YouTube.

**Tools:** Georgia (a font already on most computers), GitHub Pages for hosting, and Claude (Anthropic) for help with building and testing the site, including drawing the SVG images.