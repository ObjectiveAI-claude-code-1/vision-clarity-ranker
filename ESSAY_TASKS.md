# Vision Clarity Ranker: Task Definitions

This document defines the evaluation tasks that comprise the vision-clarity-ranker function. Each task evaluates a specific aspect of startup articulation quality, as outlined in ESSAY.md. Tasks use a 5-point scale (Poor → Excellent) and are mapped across all input items to produce comparative rankings.

---

## Dimension 1: Compression Quality

### Task 1.1: Memorability Assessment

**Purpose:** Evaluate whether the 50-character description is memorable enough to stick in someone's mind.

**Evaluation Criteria:**
- Would someone remember this description an hour later? A week later?
- Does the description create a mental image or hook that aids recall?
- Does it use concrete, vivid language rather than abstract terminology?
- Would the description survive the "telephone game" from hearing to memory to retelling?

**Strong Indicators:** Concrete imagery, specific language, unexpected phrasing, emotional resonance.
**Weak Indicators:** Generic terms, forgettable phrasing, abstract concepts, industry clichés.

**Scale:**
- Poor: Completely forgettable; indistinguishable from hundreds of other descriptions
- Weak: Slightly memorable but easily confused with similar companies
- Moderate: Reasonably memorable with some distinctive elements
- Strong: Clearly memorable with strong hooks that aid recall
- Excellent: Instantly memorable; would stick after a single hearing

---

### Task 1.2: Specificity Assessment

**Purpose:** Evaluate whether the 50-character description carves out a specific territory rather than being broadly applicable.

**Evaluation Criteria:**
- Does this describe one company or could it apply to thousands?
- Is there a clear, narrow focus rather than a vague umbrella statement?
- Would a reader know what this company does NOT do?
- Does it stake out identifiable territory in the market landscape?

**Strong Indicators:** Named customer segments, specific use cases, concrete offerings, clear boundaries.
**Weak Indicators:** "We do X for everyone," vague categories, all-encompassing claims, no boundaries.

**Scale:**
- Poor: Could apply to virtually any company; no specificity whatsoever
- Weak: Somewhat narrow but still applicable to many competitors
- Moderate: Reasonably specific with some room for confusion
- Strong: Clearly specific to a narrow category or approach
- Excellent: Could only describe this one company; fingerprint-level specificity

---

### Task 1.3: Information Density Assessment

**Purpose:** Evaluate whether the 50-character description packs maximum meaning per character.

**Evaluation Criteria:**
- Is every word earning its place, or are characters wasted on filler?
- Are meaningless words ("innovative," "revolutionary," "best-in-class") avoided?
- Does the description convey what, who, and why—or at least two of the three?
- Is there unnecessary repetition or redundancy?

**Strong Indicators:** Every word adds meaning, no filler words, multiple ideas conveyed efficiently.
**Weak Indicators:** Buzzwords, adjective soup, redundancy, characters wasted on articles or connectors.

**Scale:**
- Poor: Mostly filler words with minimal actual information conveyed
- Weak: Some useful information but significant character waste
- Moderate: Reasonable information density with some room for tightening
- Strong: High information density with minimal waste
- Excellent: Every character works; impossible to convey more meaning in the space

---

### Task 1.4: Evocative Power Assessment

**Purpose:** Evaluate whether the 50-character description creates a mental image or triggers curiosity.

**Evaluation Criteria:**
- Does reading the description activate visualization or emotional response?
- Does it make the reader want to learn more?
- Does it use concrete, sensory language rather than abstract concepts?
- Would it spark a conversation if overheard?

**Strong Indicators:** Vivid metaphors, concrete imagery, curiosity hooks, unexpected framings.
**Weak Indicators:** Dry technical descriptions, abstract concepts, passive language, no hook.

**Scale:**
- Poor: Creates no mental image; purely abstract or technical
- Weak: Faint mental image but no curiosity or engagement
- Moderate: Some evocative elements but not strongly compelling
- Strong: Creates clear mental imagery and genuine curiosity
- Excellent: Immediately evocative; impossible not to visualize and want to know more

---

## Dimension 2: Coherence

### Task 2.1: Logical Expansion Assessment

**Purpose:** Evaluate whether the full description naturally builds on the 50-character summary.

**Evaluation Criteria:**
- Does the full description expand on the compressed version logically?
- Would someone reading both feel like they're learning about the same company?
- Does the expansion feel like natural elaboration rather than a pivot?
- Is the relationship between short and long obvious and direct?

**Strong Indicators:** Clear elaboration of compressed themes, consistent focus, progressive detail.
**Weak Indicators:** Introduces entirely new concepts, changes focus, contradicts the short version.

**Scale:**
- Poor: Full description seems to be about a completely different company
- Weak: Some connection but significant drift or contradiction
- Moderate: Reasonable connection with some disconnected elements
- Strong: Clear logical relationship with natural elaboration
- Excellent: Perfect expansion; the full description is exactly what you'd expect from the summary

---

### Task 2.2: Framing Consistency Assessment

**Purpose:** Evaluate whether both descriptions use the same conceptual frame and emphasis.

**Evaluation Criteria:**
- If the short version emphasizes one value (speed, quality, price), does the long version reinforce it?
- Are the same core concepts present in both?
- Is the emotional tone consistent between short and long?
- Does the long version maintain the positioning established in the short version?

**Strong Indicators:** Same core values emphasized, consistent tone, reinforcing details.
**Weak Indicators:** Shifting emphasis, contradictory tones, new positioning introduced.

**Scale:**
- Poor: Frames completely contradict each other; seems like two different pitches
- Weak: Some consistency but noticeable shifts in emphasis or tone
- Moderate: Generally consistent with minor framing discrepancies
- Strong: Clear consistency in framing with reinforcing details
- Excellent: Perfect alignment; a single unified frame expressed at two lengths

---

### Task 2.3: Promise Delivery Assessment

**Purpose:** Evaluate whether the full description delivers on the curiosity created by the short version.

**Evaluation Criteria:**
- If the short version raises questions, does the long version answer them?
- Does the full description explain the "how" behind the "what"?
- Are hooks from the short version paid off in the long version?
- Does the reader feel satisfied after reading both, or still confused?

**Strong Indicators:** Questions answered, mechanisms explained, hooks paid off, satisfaction.
**Weak Indicators:** Questions ignored, mechanisms unclear, hooks abandoned, lingering confusion.

**Scale:**
- Poor: Full description ignores everything the short version set up; no payoff
- Weak: Some questions answered but major gaps remain
- Moderate: Most questions addressed but some payoff missing
- Strong: Clear delivery on promises with minor gaps
- Excellent: Complete payoff; every question raised is answered satisfyingly

---

## Dimension 3: Jargon Avoidance

### Task 3.1: Vocabulary Accessibility Assessment

**Purpose:** Evaluate whether the language is accessible to non-experts.

**Evaluation Criteria:**
- Would a reasonably intelligent person outside the industry understand this?
- Are technical terms defined or avoidable?
- Could you explain every word to someone unfamiliar with the field?
- Is the vocabulary inclusive rather than insider-oriented?

**Strong Indicators:** Plain language, everyday words, explanatory when technical, accessible to outsiders.
**Weak Indicators:** Industry jargon, undefined acronyms, insider language, requires domain knowledge.

**Scale:**
- Poor: Incomprehensible to anyone outside the industry; requires glossary
- Weak: Partially accessible but requires industry familiarity
- Moderate: Mostly accessible with occasional jargon that may confuse
- Strong: Clearly accessible with minimal or well-explained technical terms
- Excellent: A high school graduate could understand completely; perfectly plain language

---

### Task 3.2: Buzzword Restraint Assessment

**Purpose:** Evaluate whether words are used for their meaning rather than their impressiveness.

**Evaluation Criteria:**
- Are buzzwords ("leverage," "synergize," "disrupt," "paradigm") avoided?
- Is complex language used to clarify or to obfuscate?
- Would removing impressive-sounding words reduce meaning or just reduce noise?
- Does the language reflect genuine understanding or expertise signaling?

**Strong Indicators:** Every word earns its place through meaning, no buzzword bingo, confident simplicity.
**Weak Indicators:** Buzzword soup, complexity for its own sake, expertise signaling, hollow impressive language.

**Scale:**
- Poor: Buzzword bingo; sounds impressive but means almost nothing
- Weak: Significant buzzword usage that obscures meaning
- Moderate: Some buzzwords but mostly meaningful language
- Strong: Minimal buzzwords; language focused on meaning
- Excellent: Zero buzzwords; every word conveys distinct, useful meaning

---

## Dimension 4: Uniqueness

### Task 4.1: Competitive Differentiation Assessment

**Purpose:** Evaluate whether the description could apply only to this company or also to competitors.

**Evaluation Criteria:**
- Could a direct competitor use this exact description?
- Does the description stake out unique territory in the market?
- Would changing the company name invalidate the description?
- Is there something in the description that competitors cannot claim?

**Strong Indicators:** Unique claims, specific approach described, differentiated positioning, ownable territory.
**Weak Indicators:** Category labels, generic benefits, me-too positioning, interchangeable descriptions.

**Scale:**
- Poor: Any of 100 competitors could use this description unchanged
- Weak: Could apply to many similar companies with minor tweaks
- Moderate: Somewhat differentiated but not uniquely ownable
- Strong: Clearly describes a unique approach or position
- Excellent: Could only describe this specific company; competitors could not honestly use it

---

### Task 4.2: Identity Specificity Assessment

**Purpose:** Evaluate whether the description creates a specific identity rather than a category label.

**Evaluation Criteria:**
- Does this feel like it describes one entity or a category of entities?
- Would someone hearing this twice recognize the company?
- Is the description a fingerprint or a census classification?
- Does it create a distinct mental image of this specific company?

**Strong Indicators:** Unique combination of attributes, memorable identity, specific personality, recognizable.
**Weak Indicators:** Category only, interchangeable identity, generic personality, forgettable.

**Scale:**
- Poor: Pure category label; no identity conveyed ("A fintech company")
- Weak: Slight identity but mostly category-level
- Moderate: Some identity but could still apply to several companies
- Strong: Clear identity that distinguishes from most competitors
- Excellent: Unmistakable identity; hearing it once creates lasting recognition

---

## Dimension 5: Conceptual Crispness

### Task 5.1: Cognitive Load Assessment

**Purpose:** Evaluate the mental effort required to parse and understand the descriptions.

**Evaluation Criteria:**
- How many times does someone need to read to understand?
- Are sentences structured for easy parsing?
- Is there unnecessary complexity that taxes working memory?
- Can the core idea be grasped without re-reading?

**Strong Indicators:** Immediately graspable, simple sentence structure, logical flow, effortless comprehension.
**Weak Indicators:** Requires re-reading, convoluted structure, working memory overload, confusing flow.

**Scale:**
- Poor: Requires multiple re-reads and still confuses; high cognitive load
- Weak: Understandable but requires effort and re-reading
- Moderate: Reasonably clear but some sentences require concentration
- Strong: Easy to parse with minimal cognitive effort
- Excellent: Zero effort required; meaning flows directly into understanding

---

### Task 5.2: Standalone Clarity Assessment

**Purpose:** Evaluate whether the descriptions make sense without external context.

**Evaluation Criteria:**
- Does understanding require knowing the industry, founder, or current events?
- Can someone with no background grasp the core proposition?
- Are there unstated assumptions that create confusion?
- Does the description create its own context or depend on external knowledge?

**Strong Indicators:** Self-contained, provides necessary context, no prerequisites, standalone comprehensible.
**Weak Indicators:** Requires background, assumes knowledge, context-dependent, prerequisite-heavy.

**Scale:**
- Poor: Incomprehensible without significant background knowledge
- Weak: Requires some industry familiarity or context to understand
- Moderate: Mostly standalone but some assumptions limit clarity
- Strong: Clear to general audiences with minimal assumptions
- Excellent: Perfectly self-contained; creates all necessary context

---

### Task 5.3: Residual Questions Assessment

**Purpose:** Evaluate how many clarifying questions remain after reading both descriptions.

**Evaluation Criteria:**
- After reading, does the reader know: What is this? Who is it for? What does it do?
- Are there obvious gaps that demand follow-up questions?
- Does the description create understanding or generate confusion?
- Would the reader feel informed or more confused after reading?

**Strong Indicators:** Core questions answered, no obvious gaps, informed reader, satisfied understanding.
**Weak Indicators:** Many unanswered questions, obvious gaps, confused reader, incomplete understanding.

**Scale:**
- Poor: Creates more questions than it answers; reader more confused after reading
- Weak: Answers some questions but leaves major gaps
- Moderate: Covers basics but leaves some reasonable follow-ups
- Strong: Most questions answered with only minor areas for elaboration
- Excellent: Complete understanding; no clarifying questions necessary

---

## Holistic Assessment

### Task 6.1: Overall Vision Clarity Assessment

**Purpose:** Provide an integrated assessment of articulation quality across all dimensions.

**Evaluation Criteria:**
- Compression Quality: Is the 50-character description memorable, specific, dense, and evocative?
- Coherence: Do the short and long versions work together as a unified communication?
- Jargon Avoidance: Is the language accessible and free of buzzwords?
- Uniqueness: Does the description create a distinct, ownable identity?
- Conceptual Crispness: Is understanding immediate and effortless?

**Integration Considerations:**
- A fatal flaw in any dimension can undermine overall clarity
- Strengths compound when aligned across dimensions
- The best articulations succeed across all dimensions simultaneously
- Would an investor, employee, or customer quickly understand and remember this?

**Scale:**
- Poor: Fundamental clarity failures across multiple dimensions; communication ineffective
- Weak: Significant problems that prevent clear understanding
- Moderate: Acceptable clarity but unremarkable; room for improvement
- Strong: Clear, memorable, and distinctive with minor polish opportunities
- Excellent: Exemplary articulation; could be used as a teaching example of startup communication
