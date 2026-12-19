# Method and reusable prompt

How this was done
1. Ask ChatGPT (reasoning model, web search on) for papers by topic, 4 topics per reply, free full text only, never invent.
2. Treat every number as unverified. Download each paper's free full text yourself (curl with a normal browser user agent); convert HTML to text; save in a scratch folder.
3. Let small models (Haiku subagents) read the SAVED files, not fetch live pages (their fetch tool had its own network restrictions). They report: sample, design, findings with the paper's numbers, limits, whether the tool's claim matches, and what the paper does NOT support.
4. Spot-check key numbers with grep against the saved text.
5. Bot checks (Cloudflare "Just a moment", PMC reCAPTCHA, 403 or empty replies): do not bypass; ask the owner for the PDF instead.
6. Record verified findings; mark unread papers and unverified numbers clearly.
7. Network: in a locked-down cloud sandbox, allowed hosts had to be added by the owner's approval (PMC, NCBI, Frontiers, eLife, W3C, CORE, PLOS, JAMA, Royal Society, JMIR, Taylor and Francis). Some hosts then still returned bot checks.

Reusable prompt for the search tool (fill in the game description)
"You are a research librarian. I am designing [short game description]. I want real research that is FREE TO READ IN FULL. Hard rules: only real papers, never invent a title, author, year, DOI, number or link; if unsure say unverified; free full text only (arXiv, PubMed Central, OSF, university repositories, open-access journals, CHI and CHI PLAY open versions) with the direct PDF or HTML link, no Sci-Hub; prefer 2012 to 2025, human-subject studies with sample sizes, reviews and meta-analyses. For each paper give citation, link, study type and sample, the main finding with the actual numbers if the abstract states them, limits, how it applies to my game in one sentence, and your confidence. If evidence is thin or conflicting, say so. Do 4 topics per reply and wait for 'next'. Topics: A sound; B colour and visual design; C safety of big moments (photosensitivity, motion sickness); D game feel and anticipation; E collecting and progression; F young players, fairness, healthy play; G touch and phone use; H character appeal; I retention and return."
