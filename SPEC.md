Create a vector function that ranks startup ideas by vision and communication clarity.

Input schema:
- type: object with 'items' property
- items: array of objects with minItems: 2
- Each object has: what_company_does (string, 50-char description), what_company_will_make (string, full description)

This is a vector function that outputs a probability distribution (array of numbers summing to ~1).

Evaluate each idea's articulation quality:
1. Compression Quality - Does the 50-char description capture the essence memorably and specifically?
2. Coherence - Does the full description naturally expand the summary, or do they seem disconnected?
3. Jargon Avoidance - Is the language clear and accessible, or hidden behind buzzwords?
4. Uniqueness - Does the description feel specific to this company, or generic?
5. Conceptual Crispness - Can readers grasp the idea quickly without extensive context?

Use multiple vector.completion tasks with mapped evaluation (map: 0). Each task should use a 5-point scale with responses ranging from Poor to Excellent. Normalize scores into a probability distribution across all ideas.