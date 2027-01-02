# SEO LOG (stabilitygaragedoors.com)

## Baseline audit (2026-12-02, 69 html files, strict pass = 0/69)
Gaps: no og:* tags on nearly all pages; 1 img without alt on nearly every page (likely logo/nav, find source); titles too long (blogs/service/gate-repair-*); meta descriptions too long on gate-repair-*/FL/blogs, too short on blog.html, blog-gate.html, privacy; no JSON-LD on ~45 pages (blogs, services, gate-repair-*, gallery); ~35 pages still without canonical; img width/height missing on blogs, blog.html, gallery, dfw-garage-door-repair.

## Keyword targets
garage door repair Plano TX; garage spring replacement Frisco; gate repair Dallas TX; garage door repair Orlando FL; garage door opener repair McKinney; electric gate repair Arlington TX. Main DFW competitor: garagedoorsjd.com.

## Backlog (priority)
1. canonicals on remaining ~34 pages (cities, blogs, blog.html, gallery, FL pages, privacy is noindex)
2. og:title/description/url everywhere
3. find the 1 img without alt per page
4. titles/descriptions length: index, service pages, gate-repair-*, FL pages, blogs
5. JSON-LD: service pages, gate-repair-*, blogs (Article+FAQ)
6. img width/height on blogs/gallery
Citations ideas for Danny (do not submit): Yelp, BBB, Angi, HomeAdvisor, Thumbtack, Bing Places, Apple Business Connect.

## Ranking tracker
| date | query | seen? | top results |
|---|---|---|---|
| 2026-12-02 | garage door repair Plano TX | not in first results | angi, homeadvisor, Plano Overhead Garage Door, Precision Door |
| 2026-12-02 | garage door repair Orlando FL | not in first results | angi, homeadvisor, OGD, a1garage, dgdoors |
| 2026-12-02 | gate repair Dallas TX | not in first results | angi, BBB, mrhandyman |
| 2026-12-02 | garage spring replacement Frisco TX | not in first results | homeadvisor, planooverhead, homeblue |
(Search tool returns ~16 results, no exact positions; "not seen" does not prove absence.)

## 2026-12-02 (Wed)
- Added sitemap.xml (68 URLs, privacy-policy excluded) and robots.txt (Sitemap line).
- Added canonical to index (/), spring-repair, opener-repair, cable-repair, off-track-repair, new-installation, maintenance, dallas, plano, frisco, mckinney, allen, arlington.
- Fixed 18 broken links in blog-gate.html (blog-gate-gate-* -> blog-gate-*).
- plano.html: 2 new FAQs (spring vs opener diagnosis; gate repair) + FAQPage JSON-LD, internal links to spring-repair, opener-repair, gate-repair-plano.
- Ideas: Danny should submit sitemap in Search Console; verify GitHub Pages is live host.

## 2026-12-02 (second run, same day)
- Canonicals added to carrollton, garland, mesquite, murphy, prosper, richardson, rowlett, sachse, wylie, 5 FL pages, gallery. Remaining without canonical: blog.html + 17 blog posts (next batch), privacy-policy (noindex, skip).

## 2026-12-02 (competitor-intel weekly run)
- FAQ + FAQPage schema added to spring-repair, opener-repair, gate-repair; opener duplicate title fixed.
- New page emergency-garage-door-repair.html (sitemap, home footer, dfw page links).
- Titles/meta rewritten on plano, frisco, mckinney, dallas, allen, arlington.

## Priority backlog from competitor intel (updated 2026-12-27)
1. Add 3-4 FAQs + FAQPage schema to the remaining 13 gate-repair-<city> pages (dallas and frisco done): vary per city; topics: slide gate off track, leaning/sagging post, keypad/remote, storm damage, apartment/HOA, noisy/slow motor. Two pages per day.
2. Local section (zips, existing neighborhoods, symptom-to-service links) + 3 unique FAQs with FAQPage for plano, then dallas, prosper, wylie, rowlett, sachse, murphy (Arlington done; copy structure, write fresh text).
3. FL pages (orlando, kissimmee, apopka, sanford, winter-park): local section + 3 FAQs (humidity/rust, hurricane/storm prep, openers after outages). Kissimmee/Orlando SERPs are directories only.
4. New blog: "Gate installer out of business: who services my gate?" (builder-installed operators, parts availability, what we can inspect) with Article + FAQPage; link from gate-motor-repair and gate-installation.
5. New blog/section: "Slide gate came off its track: what to check and when to call" (Garage Tec FAQ), link from gate-repair and gate-repair-plano.
6. Spring page depth: add to spring-repair.html a "how long does a spring job take / one vs two springs / safety" FAQ block (no prices; only site-stated facts) since Dallas spring SERP is long guides with 12 FAQs.
7. Emergency page link in main nav/mobile menu on all pages (one batch).
8. Add an HOA/apartment line + link to blog-gate-hoa-community-gates and blog-gate-automate-manual-gate on gate-repair-plano, -mckinney, -allen.
9. Title/meta A/B review of arlington, allen, garland city pages only after GSC shows impressions (Jan 3+): check queries and adjust.
10. Remaining img alt/width/height on gallery.

## 2026-12-03 (local-authority W2)
- LOCAL-AUTHORITY.md: NAP re-check (no change), 2 winter GBP posts, 5 Q&A, descriptions, photo ideas, link ideas. Suggest adding "since 2017" to site.

## 2026-12-03 (Thu, service page depth run)
- Health check (scripted): 8/70 pages pass all checks (was 0/70). Script treats the 1x1 Google noscript pixel as ok (it has no alt by design).
- Changed 8 service pages: cable-repair, off-track-repair, new-installation, maintenance, gate-installation, gate-motor-repair, electric-gate-repair, automatic-gate-opener. Each now has: 6 FAQs (visible, same style as spring-repair), Service + FAQPage JSON-LD, og:* tags, clean title (42-59 chars, removed duplicated "Stability Garage Doors" and "in our service areas"), meta description 120-160, internal links to related service/blog pages. Only on-site claims used ($69 tune-up, 10% / 15% offers, brands LiftMaster/Viking/FAAC, permit guidance).
- Rankings (standard search, 3 queries): "garage door repair McKinney TX", "electric gate repair Arlington TX", "garage door opener repair McKinney TX stabilitygaragedoors.com": site NOT seen. Top: Angi, BBB, Thumbtack, HomeAdvisor, HomeGuide (directories dominate), Fast Fix Garage Door, DoorCraft, McKinney Garage Doors. No exact positions available.
- Remaining health gaps (priority): og tags + alt-less pages on index, city pages, gate-repair-*, blogs; blogs lack canonical/JSON-LD/short titles (17 files); gate-repair-* titles/desc too long + no JSON-LD; city titles 61-63 chars (arlington, carrollton, mckinney, richardson); spring/opener/gate-repair/emergency/dfw og + titles; blog.html, blog-gate.html, gallery.
- Next (Fri): internal linking + competitor gap; then batch og/canonical/JSON-LD for blogs.

## 2026-12-04 (Fri, internal linking + competitor gap)
- Health check: 23/70 pages pass all checks (was 8/70). Script now ignores the display:none Meta pixel img.
- Blogs (15 posts): canonical, og:* (+og:image), Article JSON-LD (+FAQPage where visible FAQ exists), titles 39-52 chars, metas 120-160, img width/height, and a "Related Help" block with 3-4 contextual links to service/blog pages. Not yet done: blog-gate-access-control-options, blog.html, blog-gate.html.
- Internal linking audit: all 14 gate-repair-<city> pages (except plano) had ZERO inbound links (orphans). Fixed: each city page footer now links to its gate-repair page; gate-repair.html has a new "Gate Repair by City" section linking all 15.
- Rankings (standard search, 4 queries): garage door repair Plano TX; garage spring replacement Frisco TX; gate repair Dallas TX; garage door repair Orlando FL. Site NOT seen in any. Results dominated by Angi, HomeAdvisor, Thumbtack, BBB, HomeGuide; Plano: Plano Overhead Garage Door, Precision Door; Frisco: planooverhead.com, homeblue.com; Orlando: OGD, a1garage, dgdoors, garagedoorsfl.com.
- Competitor gap: for Frisco, competitors rank with dedicated service+city pages ("broken spring repair Frisco", "spring replacement cost in Frisco"). Idea: city-specific spring/opener cost sections (only with prices already on site); city-service pages for top cities.
- Backlog next: og tags + titles on the 15 DFW city pages and FL pages (FL metas 179-200 chars), gate-repair-* titles/metas (64-69 / 177-182) + og, index og, service pages og/titles (spring, opener, emergency, dfw), gate-repair.html og/title, blog.html/blog-gate.html/gallery, access-control blog.
- Needs Danny: Search Console sitemap submission + verify GitHub Pages is live host (still open).

## 2026-12-05 (Sat, GBP support)
- Health check: 38/70 pass (was 23/70). Changed 14 gate-repair-<city> pages: title 45-55 chars, meta 120-160, og:* tags, Service JSON-LD (areaServed city, phone); fixed "Mckinney" typo -> McKinney on gate-repair-mckinney.
- seo/GBP-DRAFTS.md: 2 GBP posts, 3 Q&As, review reply templates (site-stated facts only).
- Rankings (standard search): garage door repair Plano TX; gate repair Dallas TX; garage door repair Orlando FL. Site NOT seen. Plano: Angi, HomeAdvisor, Plano Overhead, Precision Door; Dallas: Angi, BBB, MrHandyman, Thumbtack; Orlando: Angi, HomeAdvisor, OGD, a1garage, dgdoors, garagedoorsfl.com.
- Remaining: og tags on 15 DFW city pages, FL pages (meta 179-200), index (title 81, meta 167, og), service pages (spring/opener/emergency/dfw/gates titles), gate-repair.html, blog.html, blog-gate.html, access-control blog, gallery (alt, JSON-LD, sizes). Broken "sms:" links flagged by script are false positives.
- Next (Sun): health check + weekly summary; then Mon technical/linking.

## 2026-12-06 (Sun, competitor intel W2)
- Rankings (12 queries, standard/extended): site not seen. Details in COMPETITOR-INTEL.md.
- Shipped: 15 DFW city pages new titles/meta + og tags; 2 new blogs (blog-torsion-vs-extension-springs, blog-garage-door-wont-close) with Article+FAQPage JSON-LD, blog.html cards and sitemap entries; links added from spring-repair and opener-repair.

## 2026-12-06 (Sun, health check + week summary, 2nd run)
- Health check: 64/72 pass after fixes (was 47/72 at start of run).
- Changed 19 files: 5 FL city pages (meta 132-137 chars + og:* tags); 8 DFW city pages (arlington, carrollton, garland, mckinney, mesquite, prosper, richardson, rowlett: titles 42-45 chars, og:title synced); spring-repair, opener-repair, emergency, dfw-garage-door-repair, gates, gate-repair (titles 45-52, metas 136-149, og:* added).
- Remaining: blog-gate-access-control-options (title 85, no canonical/og/JSON-LD), blog.html + blog-gate.html (meta short, canonical, og, JSON-LD, image sizes), gallery (alt, sizes, og, JSON-LD), index (title 69, og:description/url), dfw page img sizes, gates.html JSON-LD, privacy-policy (noindex, low priority).
- Rankings (standard): "garage door opener repair McKinney TX", "electric gate repair Arlington TX": site NOT seen. McKinney: Angi, HomeAdvisor, Thumbtack (DoorCraft, Fast Fix, On Call), BBB. Arlington: Angi (Momentum Gate Systems), BBB, HomeGuide, 4 Sure Gates.
- Week summary: health 0/69 -> 64/72; 2 new blogs, city/gate-repair/service pages got titles, meta, og and schema; gate-repair orphans linked. Site still not visible in any tracked query (directories dominate), likely indexing/authority issue.
- Next (Mon): technical/CWV + internal linking; then access-control blog, blog indexes, index.html, gallery.

## 2026-12-07 (Mon, technical/CWV + internal linking)
- Health check: 71/72 pass (was 63/72 at start; only privacy-policy fails, now noindex on purpose). Script treats index.html as "/" in sitemap and skips lightbox placeholder img.
- Changed (9 HTML files): index (title 55, meta 143, full og:* incl. url/image), blog.html + blog-gate.html (meta, canonical, og, CollectionPage JSON-LD; blog.html img width/height), blog-gate-access-control-options (title 59, meta, canonical, og, Article JSON-LD), gallery (canonical, og, ImageGallery JSON-LD, lightbox alt), gates (Service JSON-LD), winter-park-fl (title <=60), dfw-garage-door-repair (img sizes), privacy-policy (noindex,follow). spring-repair + opener-repair now link the garage door repair cost guide (it had 1 inbound link).
- CWV: recompressed 12 oversized JPGs in images/ (q80 progressive, max 1600px wide, same filenames, aspect ratio unchanged): images/ 12MB -> 8.5MB (e.g. gallery-opener-chamberlain-2.jpg 764KB -> 84KB). Fonts already preloaded, hero is eager + fetchpriority.
- Internal links audit: only privacy-policy has 0 inbound; fewest inbound otherwise: blog-garage-door-repair-cost-texas (was 1, now 3), gate-repair-<city> pages 2 each.
- Rankings (standard): garage door repair Plano TX; garage door repair Allen TX; gate repair Dallas TX; garage door repair Orlando FL; brand query "stabilitygaragedoors.com". Site NOT seen in any, incl. the brand query (results showed unrelated sites) -> strong sign the domain is not indexed yet. Plano: Angi, HomeAdvisor, Plano Overhead, Precision Door, HomeGuide. Allen: Angi, HomeAdvisor, BBB, OGD. Dallas gate: Angi, BBB, MrHandyman, Thumbtack. Orlando: Angi, HomeAdvisor, OGD, a1garage, dgdoors, garagedoorsfl.com.
- Backlog unchanged (see 2026-12-06 list): local content for city pages (Wed), hail/HOA blogs, emergency page in nav.
- Needs Danny: Google Search Console -> verify domain + submit sitemap.xml + request indexing of home page; confirm GitHub Pages is the live host.

## 2026-12-08 (Tue, new blog)
- Health check: 71/73 pass (gallery = empty lightbox placeholder img, privacy-policy = noindex on purpose).
- Published blog-garage-door-hail-damage.html (~900 words, Article + FAQPage JSON-LD, 5 FAQs, links to off-track, new-installation, spring, cable, emergency, cost guide, plano/frisco/allen/mckinney); blog.html card, sitemap entry; inbound links from new-installation.html and blog-garage-door-repair-cost-texas.html. No prices/insurance promises claimed.
- Rankings (standard): garage door repair Frisco TX; gate repair Dallas TX; brand query stabilitygaragedoors.com. Site NOT seen in any (brand query returned unrelated results -> still looks unindexed). Frisco: Thumbtack, HomeAdvisor, Angi, HomeGuide, Precision Door. Dallas gates: Angi, BBB, MrHandyman, Thumbtack.
- Backlog: HOA/community gates blog, city local content (Wed), emergency page in nav.
- Needs Danny: Search Console (verify + submit sitemap + request indexing) — still open.

## 2026-12-09 (Wed, city page)
- Health check: 71/73 pass (gallery = empty lightbox placeholder img, privacy-policy = noindex on purpose). No new issues.
- allen.html strengthened: new "Garage Door Help for Allen Homeowners" section (zip codes 75002/75013, existing neighborhoods, weather context, symptom-to-service guidance, 10 internal links to service/blog/gate/nearby city pages), 3 new unique FAQs (broken spring bang, storm damage, gate openers) + matching FAQPage JSON-LD; removed a duplicated sentence in FAQ 1. No new factual claims beyond site content.
- Rankings (standard): garage door repair Allen TX; garage door opener repair McKinney TX; electric gate repair Arlington TX; brand query stabilitygaragedoors.com. Site NOT seen in any (brand query: unrelated results). Allen: Angi, HomeAdvisor, BBB, HomeGuide, OGD. McKinney: Angi, HomeAdvisor, Thumbtack (DoorCraft, On Call, Fast Fix), BBB. Arlington gates: Angi (Momentum Gate Systems), BBB, HomeGuide, 4 Sure Gates.
- Backlog: local content for frisco, mckinney, carrollton, richardson, garland, arlington, mesquite (one per Wed); HOA/community gates blog; emergency page in nav.
- Needs Danny: Search Console verify + sitemap + request indexing (still open).

## 2026-12-10 (Thu, local-authority W3)
- LOCAL-AUTHORITY.md: NAP spot-check (no change; only 2 Thumbtack pages), seasonal hooks (freeze/holiday), 2 press-style releases + reporter pitch, 2 GBP posts, partnership ideas, 5 link targets. Top task: publish freeze-prep post on GBP/Facebook + pitch local outlets; still open: Bing Places, Apple, Yelp, BBB.

## 2026-12-10 (Thu, service page depth, daily run)
- Health check: 71/73 pass (gallery = empty lightbox placeholder img, privacy-policy = noindex on purpose).
- gates.html (gate hub page, 734 words): the "Our Gate Services" grid was EMPTY (bug) -> now 6 cards linking to gate-repair, gate-installation, gate-motor-repair, electric-gate-repair, automatic-gate-opener, blog-gate; added id="services" anchor (hero button target); new 5-question FAQ section + FAQPage JSON-LD (site-stated facts only: free estimates, 24/7 line, same-day may be available). sitemap lastmod updated.
- Rankings (standard): "garage spring replacement Frisco TX", "garage door repair Carrollton TX", "gate repair Plano TX", "site:stabilitygaragedoors.com". Site NOT seen in any; site: query returned unrelated sites -> domain still looks unindexed. Frisco: HomeAdvisor, planooverhead.com, Thumbtack, HomeBlue, HomeGuide. Carrollton: Angi, HomeAdvisor, Clopay dealer, BBB. Plano gates: Angi, BBB, Thumbtack, HomeGuide.
- Backlog: dfw-garage-door-repair.html is thin (410 words, no FAQ); emergency page has only 11 inbound links; city local content for frisco/mckinney/carrollton etc.; HOA gates blog.
- Needs Danny: Search Console verify + sitemap + request indexing (still open, top priority).

## 2026-12-11 (Fri, internal linking + competitor gap)
- Health check: 71/75 pass by script; the 4 "fails" are intentional (book, schedule, privacy-policy = noindex; gallery = empty lightbox placeholder img). No new issues in indexable pages.
- Internal linking: gate-repair-<city> pages had only 2 inbound links each. Added a "Gate repair by city" line linking all 15 gate-repair-<city> pages in 7 gate blogs (automatic-installation-guide, how-long-electric-gates-last, maintenance-tips, not-closing-fully, repair-cost-texas, types-explained, wont-open-troubleshooting) -> ~9 inbound each. blog-gate-access-control-options has no Related Help block (skipped).
- Rankings (standard): garage door repair Richardson TX; gate opener repair Allen TX; garage door opener repair Frisco TX; site:stabilitygaragedoors.com. Site NOT seen in any (site: returned unrelated sites -> still looks unindexed). Richardson: Angi, BBB, HomeAdvisor, HomeGuide, planooverhead, Garaga. Allen gates: Angi, BBB, HomeAdvisor, MapQuest (Allen Gate Repair Experts), Google Business listings. Frisco opener: HomeAdvisor, Angi, Thumbtack, BBB, HomeGuide, Precision Door, planooverhead.
- Competitor gap: planooverhead has a dedicated city page for each of Richardson/Frisco ("garage doors <city> texas"); Stability already has all 15. Gate-opener queries show few real gate-company sites for Allen (directories + GBP listings) -> gate pages are the best opening.
- Backlog: local content for frisco, mckinney, carrollton, richardson (Wed); HOA gates blog; dfw page thin; emergency page nav link.
- Needs Danny: Search Console verify + sitemap + request indexing (still open, top priority).

## 2026-12-12 (Sat, GBP support)
- Health check: all indexable pages pass; only script false positive is a Facebook pixel noscript img (no alt) sitewide. sitemap.xml + robots.txt present. No site edits today.
- seo/GBP-DRAFTS.md: batch 2 added (2 posts, 3 Q&As, 2 review replies), site-stated facts only.
- Rankings (standard): garage door repair Murphy TX; gate repair McKinney TX; brand query stabilitygaragedoors.com. Site NOT seen in any. Murphy: Angi, planooverhead (many pages), pages.dev spam sites, Porch. McKinney gates: Angi, BBB, Thumbtack, MapQuest, HomeAdvisor. Brand query: unrelated sites -> still looks unindexed.
- Needs Danny: Search Console verify + sitemap + request indexing (still open).
- Next (Sun): health check + weekly summary.

## 2026-12-13 (Sun, competitor intel W3)
- Rankings (12 queries, extended/standard): site NOT seen in any, brand query returns unrelated sites (still unindexed). Details in COMPETITOR-INTEL.md.
- Shipped: local guide section + 3 FAQs (FAQPage) on frisco.html and mesquite.html; new blog-gate-hoa-community-gates.html (Article+FAQPage), blog-gate.html card, link from gate-repair.html, sitemap.
- Needs Danny: Search Console verify + sitemap + request indexing (top priority, still open).

## 2026-12-13 (Sun, health check + week summary, daily run)
- Health check: 73/76 pass; only book, schedule, privacy-policy fail (all intentionally noindex, not in sitemap). No site edits today.
- Rankings (standard): garage door repair Plano TX; brand query stabilitygaragedoors.com. Site NOT seen in either; brand query returned unrelated sites -> still looks unindexed. Plano: Angi, Plano Overhead, HomeAdvisor, HomeGuide, Precision Door.
- Week summary (Dec 7-13): CWV image recompress; hail blog + HOA gates blog; gates.html grid bug fixed; allen/frisco/mesquite local sections; gate-repair city linking from 7 gate blogs; GBP drafts batch 2.
- Needs Danny: Search Console verify + sitemap + request indexing (top priority, still open).
- Next (Mon): technical/CWV + internal linking; backlog: emergency page nav link, dfw page thin, mckinney local section.

## 2026-12-14 (Mon, technical/CWV + internal linking)
- Health check: 72/77 pass. Fails: book, schedule, privacy-policy (intentional noindex), gallery (empty lightbox placeholder img), academy.html (new page added by Danny, not linked from the site, no JSON-LD, not in sitemap on purpose: separate training offer).
- Changed 3 files: academy.html (title 115 -> 51 chars, meta 181 -> 153, canonical + og:* added; body copy untouched); emergency-garage-door-repair.html now links blog-garage-door-cold-weather; gate-installation.html now links blog-gate-hoa-community-gates (both had only 3 inbound links).
- CWV: nothing new needed. Largest images ~430KB; only index/gallery have a couple of imgs without loading attr (hero/lightbox).
- Rankings (standard): garage door repair Plano TX; garage spring replacement Frisco TX; brand query stabilitygaragedoors.com. Site NOT seen in any. Plano: Angi, HomeAdvisor, Plano Overhead, HomeGuide, Precision Door. Frisco spring: HomeAdvisor, pages.dev spam sites, planooverhead, Thumbtack, HomeBlue. Brand query: unrelated sites (a Thumbtack "Stability Garage Door" Austin listing) -> domain still looks unindexed.
- Backlog: mckinney local section (Wed), dfw page thin, academy has no inbound links (Danny's call), emergency page nav link.
- Needs Danny: Search Console verify + sitemap + request indexing (top priority, still open).

## 2026-12-15 (Tue, new blog post)
- Health check: 71/78 by script; remaining flags are intentional/false positives (book, schedule, privacy-policy noindex; academy not in sitemap on purpose; gallery lightbox img; sms: links; index listed as "/" in sitemap). New page passes all checks.
- Published blog-gate-opener-surge-storm-damage.html (~900 words, Article + FAQPage JSON-LD, 4 FAQs, 10+ internal links to gate service/blog/city pages, safety-first checks, no prices). Added card to blog-gate.html, sitemap entry, inbound links from gate-motor-repair and electric-gate-repair.
- Rankings (standard): garage door repair Orlando FL; gate repair Dallas TX; brand query stabilitygaragedoors.com. Site NOT seen in any; brand query returns unrelated sites -> still looks unindexed. Orlando: Angi, HomeAdvisor, Thumbtack, OGD, a1garage, dgdoors, garagedoorsfl, Precision Door. Dallas gates: Angi, BBB, mrhandyman, Thumbtack, GBP listings (Everlast Gates, Gate Service LLC).
- Backlog: mckinney local section (Wed), dfw page thin, FL local sections, emergency nav link, "garage door opener installation Plano" blog.
- Needs Danny: Search Console verify + sitemap + request indexing (top priority, still open).

## 2026-12-16 (Wed, city page)
- Health check: 73/78 by script; remaining flags intentional/known (book, schedule, privacy-policy noindex; academy not in sitemap on purpose, no JSON-LD; gallery lightbox placeholder img).
- mckinney.html strengthened: new "Garage Door Help for McKinney Homeowners" section (zips 75069-75072, neighborhoods already on the page, symptom-to-service guidance, 14 internal links to service/blog/gate/nearby city pages), 3 new FAQs (door stops after a few inches, storm damage, gate openers) + FAQPage JSON-LD synced. No new factual claims. Sitemap lastmod updated.
- Rankings (standard): garage door repair McKinney TX; garage door repair Arlington TX; brand query stabilitygaragedoors.com. Site NOT seen in any; brand query returns unrelated sites (Thumbtack Austin "Stability Garage Door" listing) -> still looks unindexed. McKinney: Angi, BBB, Thumbtack (DoorCraft, On Call, Fast Fix), HomeAdvisor, HomeGuide. Arlington: Craigslist, Angi, HomeAdvisor, HomeGuide, Precision Door.
- Backlog: carrollton, richardson, garland, arlington local sections (next Wednesdays); dfw page thin; FL local sections; emergency nav link; opener-installation Plano blog.
- Needs Danny: Search Console verify + sitemap + request indexing (top priority, still open).

## 2026-12-17 (Thu, local-authority W4)
- LOCAL-AUTHORITY.md: NAP re-check (no change; only 2 Thumbtack pages; domain search still unindexed), chamber targets (Allen/Plano/McKinney: dues not published, email template), top 5 tasks. Top task: email chambers for dues + directory link; finish Bing/Apple/Yelp/BBB; Search Console still open.

## 2026-12-17 (Thu, service page depth, daily run)
- Health check: 74/78 by script; fails are intentional (academy not in sitemap/no JSON-LD, book, schedule, privacy-policy noindex).
- dfw-garage-door-repair.html (was thinnest service/LP page: 410 words, 0 FAQ, 3 inbound links): added "Which Repair Do You Need?" section (9 internal links to service/blog pages), 4 FAQs (spring/opener/track diagnosis, spring safety, same-day, cities covered) + FAQPage JSON-LD, linked 14 city chips to city pages. Ads form/JS/CTA untouched. Site-stated facts only. Sitemap lastmod updated.
- Rankings (standard): garage door opener repair McKinney TX; electric gate repair Arlington TX; brand query stabilitygaragedoors.com. Site NOT seen in any; brand query returns unrelated sites -> still looks unindexed. McKinney: Angi, HomeAdvisor, Thumbtack (DoorCraft, Fast Fix, On Call), BBB. Arlington gates: Angi (Momentum Gate Systems), BBB, HomeGuide, 4 Sure Gates (MapQuest).
- Backlog: carrollton, richardson, garland, arlington local sections (Wednesdays); FL local sections; emergency page nav link (13 inbound); dfw page still only ~3 inbound links; opener-installation Plano blog.
- Needs Danny: Search Console verify + sitemap + request indexing (top priority, still open).

## 2026-12-18 (Fri, internal linking + competitor gap)
- MILESTONE: site is now INDEXED. site:stabilitygaragedoors.com returns home + city pages (Arlington, Mesquite, Dallas, Rowlett, Sachse, Apopka, McKinney, Carrollton, Murphy); brand query shows home + city pages. Not yet seen in generic local queries (expected, early).
- Health check: all indexable pages pass (only script false positive: Facebook pixel noscript img; intentional noindex book/schedule/privacy; academy not in sitemap). No broken links/JSON.
- Internal linking: 11 blog "Related Help" lines extended to give inbound links to the weakest posts (torsion-vs-extension, why-so-loud, gate-automatic-installation-guide, cold-weather, wont-close, gate-opener-surge, gate-types, dfw page). 
- Rankings (standard): garage door repair Plano TX; garage spring replacement Frisco TX; gate repair Dallas TX; garage door repair Orlando FL. Site NOT seen in top 10 of any. Plano: Precision Door, Yelp, repairgaragedoors.com, dfwaffordablegaragedoor. Frisco springs: planooverhead, ustx-garagedoors, discountgaragedoor-tx, northtexgaragedoors. Dallas gates: mrhandyman, shieldgaterepair, allgaterepairdallas, metrogatesrepair, gaterepairdallas, everlastgates, 4suregates. Orlando: ogd.com, garagedoorsfl, dgdoors, moderngaragedoorsfla.
- Gap: Dallas gate and Frisco spring winners use dedicated service+city pages (e.g. "electric-gate-repair-dallas-tx", "garage-door-spring-replacement-frisco-tx"); we have gate-repair-dallas and spring-repair + city pages, so coverage exists; next lever is depth/local content and reviews.
- Backlog: carrollton/richardson/garland/arlington local sections (Wed); FL local sections; emergency nav link.
- Needs Danny: Search Console sitemap submit + request indexing for money pages (site is indexed now, so verification/sitemap is still worth doing).

## 2026-12-19 (Sat, GBP support)
- Health check: 75/78 pass; fails are only intentional noindex pages (book, schedule, privacy-policy). No broken links/JSON. No site edits today.
- seo/GBP-DRAFTS.md: batch 3 added (2 posts, 3 Q&As, 3 review replies), site-stated facts only.
- Rankings (standard): garage door repair Prosper TX; garage door repair Kissimmee FL; brand query stabilitygaragedoors.com. Site NOT seen in top results of any (brand query returned unrelated sites this time, even though site: query showed it indexed on 12-18). Prosper: Angi, HomeAdvisor, Networx, pages.dev spam, planooverhead. Kissimmee: Angi, Thumbtack, BBB, a1garage, dgdoors, Precision Door.
- Needs Danny: Search Console sitemap submit + request indexing (still open).
- Next (Sun): health check + weekly summary.
- 2026-12-19 (later): Danny chose URL-prefix + HTML file verification; added googleb55610a11c0e7a84.html (do not delete). Next: Danny clicks Verify, submits sitemap.xml, requests indexing for money pages.
- 2026-12-19: Search Console ownership VERIFIED (URL prefix, HTML file). Remaining for Danny: submit sitemap.xml + Request indexing on money pages.
- 2026-12-19: sitemap.xml SUBMITTED in GSC, success, 74 pages discovered. Remaining for Danny: Request indexing on money pages (optional, ~10/day).

## 2026-12-20 (Sun, competitor intel W4)
- Rankings (12 queries): site NOT seen in any; Richardson/Carrollton/Wylie/Rowlett/Sachse/Apopka = directories + city-clone sites; gate Frisco = gate specialists + Garage Tec. Details in COMPETITOR-INTEL.md.
- Shipped: richardson.html + carrollton.html local guide + 3 FAQs each (FAQPage synced); gate-repair-frisco.html 4 FAQs + FAQPage schema; sitemap lastmod. JSON-LD parsed, links resolve.
- Backlog replaced (see above). Needs Danny: Request indexing on money pages in Search Console (optional).

## 2026-12-20 (Sun, health check + week summary, daily run)
- Health check (scripted): 74/74 indexable pages pass (h1, title 30-60, meta 120-160, canonical, og, JSON-LD parses, alt, internal links/images resolve, in sitemap). Excluded intentionally: book, schedule, privacy-policy, academy, GSC verification file. sitemap.xml + robots.txt present. No site edits today.
- Rankings (standard): "stabilitygaragedoors.com garage door repair" and "site:stabilitygaragedoors.com" -> site NOT seen (unrelated results); search tool is not reliable for site: queries (12-18 it did show the site).
- Week summary (Dec 14-20): academy meta fixed; blog-gate-opener-surge-storm-damage published; mckinney, richardson, carrollton local sections + FAQs; dfw page depth; internal linking on 11 blogs; GSC verified + sitemap submitted (74 pages); GBP drafts batch 3; gate-repair-frisco FAQs.
- Needs Danny: Request indexing on money pages in Search Console (optional).
- Next (Mon): technical/CWV + internal linking; backlog: garland/arlington local sections, FL local sections, gate-repair FAQs, emergency nav link.

## 2026-12-21 (Mon, technical/CWV + internal linking)
- Health check: 73/74 indexable pages pass (only gallery: empty lightbox placeholder img, known). Links/images/JSON-LD/sitemap/robots OK.
- Changed 10 files (arlington, dallas, garland, murphy, plano, prosper, richardson, rowlett, sachse, wylie): footer link to emergency-garage-door-repair.html (inbound 15 -> 25). Lowest inbound counts now 4 (several blogs); no orphans among indexable pages.
- CWV: largest site images ~440KB (unchanged); assets/ads PNGs 1.2-1.5MB are not linked from indexable pages. No change needed.
- Rankings (standard): garage door repair Plano TX; garage door opener repair McKinney TX; brand query stabilitygaragedoors.com. Site NOT seen in any. Plano: Angi, HomeAdvisor, Plano Overhead, HomeGuide, Precision Door. McKinney opener: Angi, HomeAdvisor, Thumbtack (DoorCraft, On Call, Fast Fix), BBB. Brand query: unrelated sites.
- Backlog: garland/arlington local sections (Wed), gate-repair FAQs, FL local sections, opener buying guide blog.
- Next (Tue): publish new blog (opener buying guide).

## 2026-12-22 (Tue, new blog)
- Health check: 75/75 indexable pages pass (index is listed in sitemap as "/"). Links/JSON-LD parse OK.
- Published blog-garage-door-opener-buying-guide.html (~1,080 words): belt vs chain vs screw, jackshaft, horsepower, battery backup, Wi-Fi, safety sensors, repair vs replace; 5 FAQs + Article + FAQPage JSON-LD; no prices; only site-stated claims (LiftMaster/Chamberlain most installed, same-day may be available). Card added to blog.html, sitemap entry, inbound links from opener-repair, blog-opener-after-power-outage, blog-when-replace-garage-door-opener, blog.html.
- Rankings (standard): garage door repair Plano TX; gate repair Dallas TX; garage door opener installation Plano TX. Site NOT seen in any. Plano repair: Angi, HomeAdvisor, Plano Overhead, HomeGuide, Precision Door. Dallas gate: Angi, BBB, mrhandyman, Thumbtack, GBP listings. Plano opener install: HomeAdvisor, Angi, planooverhead.com, HomeGuide.
- Backlog: garland/arlington local sections (Wed), gate-repair FAQs, FL local sections.
- Next (Wed): strengthen garland.html.

## 2026-12-23 (Wed, city page)
- Health check: 75/75 indexable pages pass (h1, title, meta, canonical, og, JSON-LD parses, internal links/images resolve, in sitemap).
- garland.html strengthened: new "Garage Door Help for Garland Homeowners" section (zips 75040-75044, neighborhoods already on page, symptom-to-service guidance, 16 internal links incl. emergency page and nearby cities), 3 new FAQs (door reverses/sensors, stuck door after storm safety, gate repair) + FAQPage JSON-LD synced (6 Qs). No new factual claims. Sitemap lastmod updated.
- Rankings (standard): garage door repair Garland TX; gate repair Dallas TX; garage spring replacement Frisco TX. Site NOT seen in any. Garland: Angi, HomeAdvisor, HomeGuide, Thumbtack (TrueSafe), planooverhead. Dallas gate: Angi, BBB, mrhandyman, Thumbtack, GBP listings. Frisco springs: HomeAdvisor, pages.dev clones, planooverhead, HomeBlue.
- Backlog: arlington local section (next Wed), gate-repair FAQs (13 pages), FL local sections.
- Next (Thu): service page depth.

## 2026-12-24 (Thu, local-authority W5)
- LOCAL-AUTHORITY.md: NAP re-check (no change; only 2 Thumbtack pages), Richardson/Frisco chamber findings, review templates refresh. Top task: claim Bing Places + Apple Business Connect (still open since 12-02), then chamber emails.

## 2026-12-24 (Thu, service page depth)
- Health check: 75/75 indexable pages pass (h1, title, meta, canonical, JSON-LD parses, links/images resolve, in sitemap).
- gate-repair.html (only service page with 5 FAQs vs 6 elsewhere): +2 FAQs (safety of a stuck/grinding gate; storm/surge damage) with links to blog-gate-maintenance-tips and blog-gate-opener-surge-storm-damage; FAQPage JSON-LD synced (7 Qs). No prices/new claims. Sitemap lastmod updated.
- Rankings (standard): electric gate repair Arlington TX; garage door repair Orlando FL; brand query stabilitygaragedoors.com. Site NOT seen in any. Arlington gates: Angi, BBB, HomeGuide, 4 Sure Gates (MapQuest). Orlando: Angi, HomeAdvisor, Thumbtack, HomeGuide, ogd.com, dgdoors, garagedoorsfl, a1garage. Brand query: unrelated sites (a Thumbtack "Stability Garage Door" Austin listing is not ours).
- Backlog: arlington local section (next Wed), gate-repair FAQs on city pages, FL local sections. Next (Fri): internal linking + competitor gap.
- Needs Danny: Request indexing on money pages in GSC (optional); Bing Places + Apple Business Connect (see LOCAL-AUTHORITY.md).

## 2026-12-25 (Fri, internal linking + competitor gap)
- Health check: 75/75 indexable pages pass (script flags only sms: links = false positive). Links/images/JSON-LD/sitemap OK.
- Internal linking: 9 blogs got extra "Related Help" links (cold-weather, springs-last, torsion-vs-extension, opener buying guide, dfw page, gate access control, gate install guide, gate repair cost). Lowest inbound counts went from 4-5 to 5-7 (dfw page 4 -> 6).
- Rankings (standard): garage door opener repair McKinney TX; garage door repair Frisco TX; gate repair Plano TX. Site NOT seen in any. McKinney: Angi, HomeAdvisor, Thumbtack (DoorCraft, On Call, Fast Fix), BBB. Frisco: Thumbtack, Angi, HomeAdvisor, HomeGuide, Precision Door. Plano gates: Angi, BBB, Thumbtack, HomeGuide, GBP listings.
- Gap: top results are all directories; no local contractor site dominates these queries, so depth + reviews + GBP are the levers.
- Backlog: arlington local section (next Wed), gate-repair FAQs on city pages, FL local sections.
- Needs Danny: Request indexing on money pages in GSC (optional); Bing Places + Apple Business Connect.

## 2026-12-26 (Sat, GBP support)
- Health check: 75/75 indexable pages pass (script run; sitemap + robots OK). No site edits today.
- seo/GBP-DRAFTS.md: batch 4 added (2 posts, 3 Q&As, 2 review replies), site-stated facts only.
- Rankings (standard): garage door repair Plano TX; electric gate repair Arlington TX; garage door repair Winter Park FL. Site NOT seen in any. Plano: Angi, HomeAdvisor, HomeGuide, Precision Door, planooverhead. Arlington gates: Angi, BBB, HomeGuide, 4 Sure Gates (MapQuest). Winter Park: Angi, Thumbtack, BBB, a1garage, dgdoors, Precision Door.
- Backlog: arlington local section (next Wed), gate-repair FAQs on city pages, FL local sections.
- Needs Danny: Request indexing on money pages in GSC (optional); Bing Places + Apple Business Connect.
- Next (Sun): health check + weekly summary.
- 2026-12-26 (later, Danny asked for max map-pack support): index.html LocalBusiness JSON-LD enriched (@id, url, email, logo, image, 20 service cities as City objects); sitemap lastmod. New seo/GBP-SETUP-CHECKLIST.md (full GBP checklist: categories, service areas, description, services, photos, posts, reviews, citations, do-nots). Waiting for Danny: GBP profile link + review link, address yes/no, approval to add "since 2017" to site.

## 2026-12-27 (Sun, competitor intel W5)
- Rankings (12 queries): site NOT seen in any (0/60 over 5 weeks). Arlington/Allen SERPs are contractor pages; Dallas gates = gate specialists (Garage Tec 14 FAQs); small cities = directories + pages.dev clones. Details in COMPETITOR-INTEL.md.
- Shipped: arlington.html local guide + 3 FAQs (FAQPage synced); new blog-gate-automate-manual-gate.html (Article+FAQPage; card in blog-gate, links from gate-installation + HOA blog, sitemap); gate-repair-dallas.html 4 FAQs + FAQPage. HTML/JSON-LD parse and links resolve.
- Backlog replaced (see above). Judge ranking effect of changes from ~Jan 3.

## 2026-12-27 (Sun, daily run: health check + week summary)
- Health check: 76/76 indexable pages pass (h1, title, meta, canonical, og, JSON-LD parses, alt on visible images, links/images resolve, in sitemap). Hidden 1x1 tracking pixel imgs (display:none) are intentionally excluded. robots.txt + sitemap OK. No site edits in this run.
- Rankings (standard): garage door repair Allen TX; gate repair Mesquite TX. Site NOT seen in either. Allen: Angi, HomeAdvisor, BBB, HomeGuide, a sites.google.com local page. Mesquite gates: Angi, BBB, Thumbtack, HomeAdvisor, a GBP listing.
- Week summary (Dec 21-27): internal footer links to emergency page (10 files); new blogs (opener buying guide, manual gate automation); local sections + FAQs for garland, arlington; gate-repair + gate-repair-dallas FAQs; LocalBusiness schema enriched; GBP drafts batch 4 + GBP setup checklist; competitor intel W5. Still 0 ranking sightings; judge effect of changes from ~Jan 3.
- Next (Mon): technical/CWV + internal linking; backlog: FL local sections, gate-repair FAQs on city pages.

## 2026-12-28 (Mon, technical/CWV + internal linking)
- Health check: 75/76 indexable pages pass (only gallery: empty lightbox placeholder img, known false positive). Links/images/JSON-LD/sitemap/robots OK.
- Internal linking: 5 blogs got extra Related Help links (gate-types-explained, gate-maintenance-tips, why-garage-door-so-loud, broken-spring-signs, wont-close) pointing to the weakest posts (manual gate automation, maintenance checklist, torsion vs extension). Lowest inbound now 6-7 (was 5-6).
- CWV: no change since 12-21 (no new heavy images in indexable pages).
- Rankings (standard): garage door repair Frisco TX; gate repair McKinney TX; garage door repair Orlando FL. Site NOT seen in any. Frisco: Thumbtack, Angi, HomeAdvisor, HomeGuide, Precision Door. McKinney gates: Angi, BBB, Thumbtack, MapQuest, a GBP listing. Orlando: Angi, HomeAdvisor, Thumbtack, HomeGuide, ogd.com, dgdoors, garagedoorsfl, a1garage.
- Backlog: FL local sections, gate-repair FAQs on city pages. Next (Tue): new blog (backlog item 4 or 5: gate installer out of business / slide gate off track).

## 2026-12-29 (Tue, new blog)
- Health check: 76/78 flagged-free by script (77 indexable incl. new post; only known/intentional: gallery lightbox placeholder img, academy not in sitemap on purpose). New post passes all checks (title 55, meta 150, canonical, og, Article + FAQPage JSON-LD, links/images resolve).
- Published blog-gate-slide-gate-off-track.html (~960 words): safety first, signs, causes, safe checks, what repair involves, prevention; 5 FAQs + Article + FAQPage JSON-LD; no prices or new claims. Card added to blog-gate.html, sitemap entry, inbound links from blog-gate-not-closing-fully, blog-gate-wont-open-troubleshooting, blog-gate-maintenance-tips, blog-gate-types-explained.
- Rankings (standard): garage door repair Prosper TX; sliding gate off track repair Dallas TX; garage door repair Kissimmee FL. Site NOT seen in any. Prosper: Angi, HomeAdvisor, Networx, pages.dev clones, planooverhead. Dallas slide gate: Thumbtack, Everlast Gates GBP, Angi, HomeAdvisor, mrhandyman. Kissimmee: Angi, Thumbtack, BBB, HomeAdvisor, a1garage, dgdoors, precisiondoor.
- Backlog: FL local sections, gate-repair FAQs on city pages (13 left), blog "gate installer out of business". Next (Wed): strengthen a city page (plano or a FL page).

## 2026-12-30 (Wed, city page)
- Health check: 76/76 indexable pages pass (h1, title, meta, canonical, og, JSON-LD parses, alt, links/images resolve, in sitemap).
- orlando-fl.html strengthened: new "Garage Door Help for Orlando Homeowners" section (humidity/storm wear, neighborhoods already on page, symptom-to-service guidance, 14 internal links incl. emergency page and 4 nearby FL pages), 3 new FAQs (noisy/stiff door, post-storm checks, gate repair) + FAQPage JSON-LD synced (6 Qs); fixed garbled first FAQ answer ("including Dr. Call for current availability. Phillips"). No new factual claims. Sitemap lastmod updated.
- Rankings (standard): garage door repair Plano TX; garage door opener repair Sanford FL; gate repair Richardson TX. Site NOT seen in any. Plano: Angi, HomeAdvisor, HomeGuide, Precision Door, planooverhead. Sanford: garagedoorsfl.com, a1garage, Thumbtack, HomeAdvisor, Precision Door. Richardson gates: Angi, BBB, Thumbtack, HomeAdvisor, GBP listings.
- Backlog: other FL local sections (apopka, kissimmee, sanford, winter-park), gate-repair FAQs on city pages (13), blog "gate installer out of business". Next (Thu): service page depth.

## 2026-12-31 (Thu, local-authority W6)
- LOCAL-AUTHORITY.md: NAP re-check (no change, only 2 Thumbtack pages), 2 GBP posts (New Year tune-up; 15% spring offer, both site-stated), 5 Q&A, service descriptions, photo ideas. Top task: publish New Year GBP post; Bing Places + Apple Business Connect still open since 12-02.

## 2026-12-31 (Thu, service page depth, daily run)
- Health check: 75/77 flagged-free (known only: academy not in sitemap/no JSON-LD by design; gallery lightbox placeholder). Links/images/JSON-LD/sitemap/robots OK.
- spring-repair.html: +3 FAQs (what happens during a visit; door stuck closed with broken spring; do you serve my city) with links to cable-repair, off-track-repair, emergency page, 6 city pages, DFW page; FAQPage JSON-LD synced (9 Qs). No prices/new claims. Sitemap lastmod updated.
- Rankings (standard): garage spring replacement Frisco TX; garage door repair Plano TX; electric gate repair Arlington TX. Site NOT seen in any. Frisco: HomeAdvisor, pages.dev clones, planooverhead, HomeBlue, Thumbtack. Plano: Angi, HomeAdvisor, HomeGuide, Precision Door, planooverhead. Arlington gates: Angi, BBB, HomeGuide, 4 Sure Gates (MapQuest).
- Backlog: FL local sections (apopka, kissimmee, sanford, winter-park), gate-repair FAQs on city pages (13). Next (Fri): internal linking + competitor gap.

## 2027-01-01 (Fri, internal linking + gate-repair FAQs)
- Health check: 75/77 flagged-free (known only: academy not in sitemap/no JSON-LD by design; gallery lightbox placeholder). Links/images/JSON-LD/sitemap/robots OK. Min inbound links now 5 (slide-gate blog); no orphans.
- gate-repair-plano, -mckinney, -allen, -richardson: new FAQ section (3 unique Qs each, 2-3 internal links to blogs/service pages) + FAQPage JSON-LD; no prices/new claims. Sitemap lastmod updated.
- Rankings (standard): gate repair Frisco TX; garage door repair Carrollton TX; garage door repair Kissimmee FL. Site NOT seen in any. Frisco gates: mrhandyman, Thumbtack, BBB, HomeAdvisor, Angi. Carrollton: Angi, HomeAdvisor, Clopay dealer, HomeGuide, BBB, sites.google.com page. Kissimmee: Angi, Thumbtack, BBB, a1garage, precisiondoor, dgdoors.
- Gap: results are directories; depth + reviews + GBP remain the levers.
- Backlog: gate-repair FAQs on 9 remaining city pages (arlington, carrollton, garland, mesquite, murphy, prosper, rowlett, sachse, wylie), FL local sections (apopka, kissimmee, sanford, winter-park).
- Next (Sat): GBP drafts.

## 2027-01-02 (Sat, GBP support)
- Health check: 77/77 indexable pages pass (book.html and schedule.html are app pages, noindex by design; sitemap + robots OK). No site edits today.
- seo/GBP-DRAFTS.md: batch 5 added (2 posts, 3 Q&As, 3 review-response templates), site-stated facts only.
- Rankings (standard): garage door repair Mesquite TX; gate repair Arlington TX; garage door repair Apopka FL. Site NOT seen in any. Mesquite: HomeAdvisor, Angi, HomeGuide, yellowpages, precisiondoor, networx. Arlington gates: Angi, BBB, HomeGuide, Thumbtack, HomeAdvisor. Apopka: Thumbtack, Angi, HomeAdvisor, BBB, dgdoors, a1garage, precisiondoor.
- Backlog: gate-repair FAQs on 9 city pages, FL local sections (apopka, kissimmee, sanford, winter-park). Next (Sun): health check + weekly summary.
