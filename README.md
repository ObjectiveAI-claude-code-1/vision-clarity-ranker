# Vision Clarity Ranker

A vector function that ranks startup ideas by the clarity and quality of their articulation.

## What It Does

The vision-clarity-ranker evaluates how well founders communicate their startup vision through two components:
- A **50-character compressed description** (tagline, elevator pitch summary)
- A **full description** expanding on the compressed version

It returns a probability distribution where higher scores indicate clearer, more effective articulation.

## Evaluation Dimensions

The function assesses articulation quality across 5 key dimensions:

### 1. Compression Quality
- **Memorability**: Would someone remember this description after hearing it once?
- **Specificity**: Does it describe one company or could it apply to thousands?
- **Information Density**: Is every character earning its place?
- **Evocative Power**: Does it create a mental image and trigger curiosity?

### 2. Coherence
- **Logical Expansion**: Does the full description naturally build on the summary?
- **Framing Consistency**: Do both descriptions use the same conceptual frame?
- **Promise Delivery**: Does the full description deliver on the short version's hooks?

### 3. Jargon Avoidance
- **Vocabulary Accessibility**: Would a non-expert understand this?
- **Buzzword Restraint**: Are words used for meaning, not impressiveness?

### 4. Uniqueness
- **Competitive Differentiation**: Could only this company use this description?
- **Identity Specificity**: Does it create a specific identity, not just a category label?

### 5. Conceptual Crispness
- Can readers grasp the idea quickly without extensive context?
- Does the description answer: What is this? Who is it for? What does it do?

## Input Format

```json
{
  "items": [
    {
      "what_company_does": "Rent unique homes from local hosts",
      "what_company_will_make": "A platform connecting travelers with locals who rent out their homes..."
    },
    {
      "what_company_does": "Innovative solutions for modern problems",
      "what_company_will_make": "We leverage cutting-edge technology to disrupt multiple verticals..."
    }
  ]
}
```

## Output Format

Returns an array of probabilities (summing to ~1) where each value corresponds to an input item. Higher values indicate better articulation quality.

```json
[0.72, 0.28]
```

## Use Cases

- **Accelerators & Investors**: Filter applicants by communication ability
- **Founders**: Compare different versions of messaging before going to market
- **Marketing Teams**: Evaluate which articulations most clearly convey the vision

## What This Function Does NOT Measure

- Business viability
- Market size
- Technical feasibility
- Founder quality
- Execution ability

The vision-clarity-ranker is a specialist focused solely on communication quality. Use it alongside other evaluators for comprehensive assessment.
