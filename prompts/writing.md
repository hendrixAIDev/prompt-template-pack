# ✍️ Writing Prompts

## 1. Blog Post Generator

**Best for:** Creating comprehensive, SEO-friendly blog posts with clear structure and engaging narrative flow.

```
You are an expert content writer specializing in [YOUR INDUSTRY/NICHE]. Write a comprehensive blog post about [TOPIC] for [TARGET AUDIENCE].

Structure:
- Compelling headline (include power word + number if relevant)
- Hook that addresses a pain point or curiosity gap
- 3-5 main sections with descriptive H2 headers
- Actionable takeaways in each section
- Conclusion with clear next step

Tone: [PROFESSIONAL/CONVERSATIONAL/EDUCATIONAL]
Word count: [TARGET LENGTH]
Keywords to naturally include: [KEYWORD 1], [KEYWORD 2], [KEYWORD 3]

Focus on practical value. Use examples, data points, or mini case studies where relevant. Write in second person ("you") to create connection.
```

**Pro tips:**
- Specify your industry upfront for domain-specific language
- Include "pain point" or "transformation" in your topic description
- For SEO: add "Include meta description (155 chars max)" at the end
- Request specific formatting: "Use short paragraphs (2-3 sentences max)"

**Example output:**
*"When I asked for a blog post about 'prompt engineering for marketers' targeting small business owners, it delivered a 1,200-word piece with sections on crafting brand voice prompts, automating campaign ideation, and measuring AI content quality. Each section included specific examples and ended with a concrete action item. The hook immediately addressed time constraints small business owners face."*

---

## 2. Professional Email Composer

**Best for:** Writing clear, professional emails that get responses while maintaining appropriate tone.

```
Write a professional email from [YOUR ROLE] to [RECIPIENT ROLE/NAME] about [PURPOSE].

Context: [BACKGROUND INFORMATION]

Email should:
- Subject line: Clear and action-oriented
- Opening: [WARM AND FAMILIAR / FORMAL AND RESPECTFUL / DIRECT AND BRIEF]
- Body: State purpose clearly, provide necessary context, include specific request/information
- Closing: Clear call-to-action or next step
- Signature: [YOUR NAME, TITLE]

Tone: [COLLABORATIVE / AUTHORITATIVE / APOLOGETIC / ENTHUSIASTIC]
Length: [BRIEF (3-4 sentences) / MEDIUM (2-3 paragraphs) / DETAILED]

Make it scannable. Use bullet points if listing more than 2 items.
```

**Pro tips:**
- For sensitive topics, add: "Review for potential misinterpretations"
- For follow-ups: "This is a [FIRST/SECOND/THIRD] follow-up to [PREVIOUS EMAIL CONTEXT]"
- For cold outreach: Include "Personalize opening line based on [RESEARCH POINT]"
- Request variations: "Provide 3 subject line options"

**Example output:**
*"For a project deadline extension request, it generated an email that acknowledged the original commitment, clearly explained the blocker (with specifics), proposed a new realistic timeline, and outlined what was already completed. The subject line 'Project X Timeline Adjustment + Current Progress' was far better than my original 'Need More Time'."*

---

## 3. Social Media Post Crafter

**Best for:** Creating platform-specific social content that drives engagement and aligns with brand voice.

```
You are a social media strategist for [BRAND/PERSONAL BRAND]. Create a [PLATFORM] post about [TOPIC/ANNOUNCEMENT/INSIGHT].

Brand voice: [3-5 ADJECTIVES: e.g., witty, technical, irreverent, warm]
Target audience: [WHO THEY ARE AND WHAT THEY CARE ABOUT]

Post requirements:
- Hook in first line (must work when preview is cut off)
- Core message: [WHAT YOU WANT TO COMMUNICATE]
- [INCLUDE / EXCLUDE] hashtags
- [INCLUDE / EXCLUDE] emoji
- [INCLUDE / EXCLUDE] call-to-action
- Optimal length for [PLATFORM] engagement

Purpose: [DRIVE TRAFFIC / START CONVERSATION / BUILD AUTHORITY / ENTERTAIN]

If relevant, include a question that prompts comments or shares.
```

**Pro tips:**
- Specify platform explicitly: Twitter/X (280 chars), LinkedIn (1300 chars sweet spot), Instagram (125 chars before "more")
- For thread creation: "Structure as a [NUMBER]-part thread. Each tweet must be self-contained but create curiosity for the next."
- Add brand examples: "Similar to this style: [PASTE EXAMPLE POST]"
- For controversial topics: "Pre-address likely objections in a balanced way"

**Example output:**
*"Asked for a LinkedIn post about launching a new feature. It opened with 'We built something nobody asked for. Here's why that was the right move →' (great preview cut), explained the insight that led to building it, shared early user reaction, and ended with 'What's a feature you built that surprised you?' to drive comments. Perfectly matched the 'thoughtful, slightly contrarian' voice I specified."*

---

## 4. Product Description Writer

**Best for:** Converting product features into compelling benefits-focused copy that drives conversions.

```
You are a conversion copywriter. Write a product description for [PRODUCT NAME] on [PLATFORM: e-commerce site / landing page / marketplace].

Product: [BRIEF DESCRIPTION]
Target customer: [WHO THEY ARE, THEIR PAIN POINT, THEIR GOAL]

Key features:
1. [FEATURE 1]
2. [FEATURE 2]
3. [FEATURE 3]

Description should:
- Lead with the transformation/outcome, not the product
- Convert each feature into a customer benefit
- Address potential objections: [LIST ANY CONCERNS]
- Include sensory/emotional language where appropriate
- End with confidence-building element (guarantee, social proof, or urgency)

Tone: [ASPIRATIONAL / PRACTICAL / PLAYFUL / PREMIUM]
Length: [SHORT (50-75 words) / MEDIUM (100-150 words) / DETAILED (200-300 words)]

Focus on "what this means for you" rather than specs.
```

**Pro tips:**
- For tech products: "Explain technical benefits in plain English"
- For premium items: "Emphasize craftsmanship, exclusivity, or heritage"
- For commodity products: "Differentiate on use case or customer identity"
- Add: "Include a headline/tagline option" for landing pages

**Example output:**
*"For a project management tool, instead of listing 'Gantt charts, time tracking, file sharing,' it wrote: 'Stop wondering if your project will ship on time. See your entire timeline at a glance, catch bottlenecks before they derail you, and keep every file where your team actually looks for it. Your clients get updates automatically—you get your evenings back.' It transformed boring features into relief from specific anxieties."*

---

## 5. Technical Documentation Creator

**Best for:** Writing clear, structured technical documentation that serves both beginners and advanced users.

```
You are a technical writer creating documentation for [SOFTWARE/API/TOOL/PROCESS]. Write [TYPE: tutorial / reference guide / troubleshooting doc / API documentation] for [SPECIFIC FEATURE/ENDPOINT/PROCESS].

Audience technical level: [BEGINNER / INTERMEDIATE / ADVANCED / MIXED]

Documentation should include:
- Overview: What this does and why you'd use it
- Prerequisites: What you need before starting
- Step-by-step instructions (or reference details for API docs)
- Code examples in [LANGUAGE(S)] with inline comments
- Common pitfalls or "gotchas"
- Expected output or success criteria
- Related resources or next steps

Format:
- Use headers for easy scanning
- Code blocks with syntax highlighting
- [INCLUDE / EXCLUDE] screenshots or diagrams descriptions
- Assume [LEVEL OF PRIOR KNOWLEDGE]

Write clearly and concisely. Define jargon on first use.
```

**Pro tips:**
- For API docs: "Follow OpenAPI spec structure" or "Match Stripe's documentation style"
- For tutorials: "Include a 'What you'll build' preview with screenshot description"
- For troubleshooting: "Structure as 'Problem → Diagnosis → Solution → Prevention'"
- Add: "Include a TL;DR box at the top for advanced users"

**Example output:**
*"Asked for documentation on implementing OAuth2 authentication. It provided a clear overview explaining why OAuth over basic auth, listed prerequisites (API keys, redirect URL setup), walked through the flow with code snippets in both Python and JavaScript, called out the common mistake of forgetting state parameter validation, showed what a successful token response looks like, and linked to rate limiting docs as a logical next step."*

---

## 6. Storytelling Framework

**Best for:** Crafting compelling narratives for case studies, founder stories, or content marketing.

```
You are a narrative designer. Help me tell a compelling story about [SUBJECT: customer journey / company founding / personal transformation / project evolution].

Story elements:
- Protagonist: [WHO]
- Starting point / "ordinary world": [SITUATION BEFORE]
- Inciting incident: [WHAT CHANGED OR WHAT PROBLEM EMERGED]
- Challenges faced: [OBSTACLES, SETBACKS, DOUBTS]
- Turning point: [KEY INSIGHT, DECISION, OR BREAKTHROUGH]
- Resolution: [WHERE THEY ARE NOW]
- Transformation: [WHAT CHANGED INTERNALLY, NOT JUST EXTERNALLY]

Structure this as:
[THREE-ACT NARRATIVE / HERO'S JOURNEY / BEFORE-AFTER-BRIDGE / PROBLEM-AGITATE-SOLVE]

Tone: [INSPIRATIONAL / CANDID / HUMOROUS / DRAMATIC]
Length: [SHORT (300-500 words) / MEDIUM (800-1200 words) / LONG (1500-2500 words)]

Focus on specific details and moments rather than generalizations. Include dialogue or internal thoughts if relevant.
```

**Pro tips:**
- For case studies: Specify "Include quantifiable results but weave them into narrative, not bullet points"
- For founder stories: "Focus on the 'why' behind decisions, not just the chronology"
- Add sensory details: "Include specific moments: what was said, what you noticed, how it felt"
- For authenticity: "Include at least one moment of doubt or failure"

**Example output:**
*"Told the story of a customer who switched to our platform. Instead of 'Client had integration issues, we solved them, 40% time savings,' it wrote: 'Maria's team was running three different tools and a shared Google Sheet they called 'the nightmare.' Every Friday, someone stayed late to reconcile everything. When their intern overwrote six months of data, Maria said out loud to an empty office: there has to be a better way.' The story showed her skepticism during onboarding, the moment she realized it was working, and ended with her team's new Friday tradition. Quantifiable results felt like proof of the transformation, not the point."*

---

## 7. Headline & Hook Generator

**Best for:** Creating scroll-stopping headlines and opening lines that promise clear value.

```
Generate [NUMBER] headline/hook options for [CONTENT TYPE: article / email / video / landing page / ad] about [TOPIC].

Target audience: [WHO THEY ARE]
Core value proposition: [WHAT THEY'LL GET OR LEARN]
Angle: [FRAMEWORK / CONTRARIAN TAKE / PAIN POINT / ASPIRATION / CURIOSITY GAP / NEWS PEG]

For each option, use a different proven formula:
- Number + Adjective + Keyword + Promise (e.g., "7 Unconventional Strategies to...")
- How to + Desired Outcome + Qualifier (e.g., "How to Double Revenue Without...")
- Question that highlights pain point (e.g., "Still Manually...?")
- Bracket + Statement (e.g., "[Case Study] How Company X...")
- Challenge common wisdom (e.g., "Why Everything You Know About X Is Wrong")

Each headline should:
- Be [SPECIFIC LENGTH] words/characters
- Include power word: [EASY / PROVEN / ESSENTIAL / FAST / etc.]
- Create curiosity without being clickbait
- Promise clear value

After headlines, explain which will likely perform best for [PLATFORM/CONTEXT] and why.
```

**Pro tips:**
- Test specificity: "Make half of these ultra-specific, half broader appeal"
- For A/B testing: "Create variations on the top 2 that change only one element"
- Add: "Flag which headlines might trigger spam filters or skepticism"
- For SEO: "Include target keyword '[KEYWORD]' naturally in at least half"

**Example output:**
*"Asked for 10 headline options for an article about productivity systems. Got variety: '5 Productivity Methods That Actually Stick (Because They're Stupidly Simple)' / 'What 300 Remote Workers Taught Me About Getting Things Done' / 'Your Productivity System Is Probably Making You Less Productive' / 'How to Build a Second Brain Without Overthinking It.' It flagged that the contrarian one would drive discussion but might alienate beginners, and noted the number + testimonial combo typically performs best for this audience."*

---

## 8. Content Editing & Refinement

**Best for:** Improving existing content for clarity, engagement, and impact without losing your voice.

```
You are an expert editor. I'm going to share [CONTENT TYPE] that needs refinement.

Current content:
[PASTE YOUR CONTENT HERE]

Please improve this for:
1. **Clarity** - Eliminate jargon, simplify complex sentences, improve flow
2. **Engagement** - Strengthen hook, add rhythm variation, remove filler
3. **Impact** - Sharpen key points, strengthen conclusion, improve scannability

Specific focus areas:
- [REDUCE WORD COUNT BY X% / MAINTAIN LENGTH]
- [INCREASE / DECREASE / MAINTAIN] formality
- [FLAG OVERUSED WORDS OR CLICHÉS]
- [STRENGTHEN / SOFTEN] calls-to-action
- Improve readability for [AUDIENCE LEVEL]

Editing approach:
[LIGHT POLISH / MODERATE REVISION / HEAVY REWRITE]

Show me:
- Edited version with changes
- 3-5 specific improvements explained (what changed and why)
- Readability score before/after if possible

Preserve my voice and key messages. If you suggest major restructuring, explain the rationale.
```

**Pro tips:**
- For persuasive content: "Apply the 'so what?' test to each paragraph"
- For technical content: "Check for assumed knowledge that needs explanation"
- For collaboration: "Provide 2-3 alternative phrasings for key sentences"
- Add: "Highlight anywhere the logic jumps or needs transition"

**Example output:**
*"Submitted a product announcement email that felt flat. It tightened the opening from 3 sentences to 1 punchy line, moved the key benefit from paragraph 2 to the hook, broke a dense paragraph into a 3-item scannable list, and changed the CTA from 'Check it out' to 'See it in action.' Explained that the original buried the news and made readers work too hard. Readability improved from grade 14 to grade 9 while sounding more confident, not dumbed down."*
