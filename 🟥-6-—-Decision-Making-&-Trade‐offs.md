# 1 — Difficult technical decision?

> ❓ Tell me about a difficult technical decision?

> One of the most difficult technical decisions I made was during the **design of the inbound file processing system**, where I had to decide how to handle **multiple file versions across services**.

⚠️ **SITUATION:**  
We had multiple backend services consuming inbound files, and each service was implementing its own logic to handle different file versions. This created duplication, inconsistent behavior, and growing maintenance overhead.

We needed a better approach, but there were multiple possible solutions.

🎯 **TASK:**  
My responsibility was to propose a design that could:
* Handle evolving file versions
* Avoid duplication across services
* Remain maintainable and scalable
* Not break existing consumers

🚀 **ACTION:**  
The difficult decision was **where to handle versioning logic**.

We had two options:
1. Keep version handling inside each service
  * Simple locally 
  * But leads to duplication and inconsistency
2. Introduce a centralized, structured versioning approach using shared metadata + design pattern-based handling

I advocated for a second approach, even though it required:
* Coordination with the Platform team to introduce **explicit version metadata in the interface**
* Some upfront migration effort across services
* Additional design complexity initially

I chose this because:
* It reduced long-term maintenance cost
* Ensured consistency across services
* Made future version changes easier to manage

To implement it cleanly, I used a **Template Method-based approach** so that:
* Common processing logic was centralized
* Version-specific logic was isolated and extendable 
* New versions could be added without modifying existing code

I also ensured **backward compatibility**, so existing consumers were no impacted during migration.

🏆 **RESULT:**  
* Eliminated duplicated version handling across services
* Improved consistency and maintainability
* Made onboarding of new file versions significantly easier
* Reduced risk of regression when introducing changes

🤔 **REFLECTION (Why it was difficult):**  
It was a difficult decision because it involved choosing between a **quick local solution vs a more scalable system-level design**. The scalable approach required more coordination and upfront effort, but it paid off in long-term maintainability.

🔥 **Strong closing line:**  
> The key trade-off was short-term simplicity versus long-term scalability, and I chose the option that minimized technical debt and improved system consistency.

***

# 2 — Balance speed vs quality?

> ❓ Describe a time you had to balance speed vs quality?

> One clear example was when I worked on a **Shipment Reporting feature** in backend system where we had a tight delivery timeline, but the requirements were sill evolving.

⚠️ **SITUATION:**  
We had a business commitment to deliver a reporting capability quickly. However, the requirements around filtering, grouping, and edge cases were not fully finalized, which created uncertainty in the implementation.

🎯 **TASK:**  
My responsibility was to deliver the feature on time while ensuring that solution remained correct, maintainable, and did not required major rework later.

🚀 **ACTION:**  
Initially, I faced trade-off:
* If I optimized for speed, I risked building something incorrectly
* If I optimized for perfect design upfront, I risked missing the deadline

So I took a **balanced approach:**  
* First, I build a **minimal but correct core implementation** focusing only on confirmed requirements (speed + stability)
* Avoided over-engineering advanced features that were still unclear
* Introduced **clear separation in the code** so future changes could be added safely
* Worked closely with stakeholders to validate outputs early instead of waiting for full completion
* After initial delivery, I iteratively refined the solution to handle edge cases and improve design quality

This allowed me to deliver value quickly without locking us into a poor design.

🏆 **RESULT:**  
* We met the initial delivery timeline
* The system remained stable and correct for core use cases
* Later refinements were easier because the initial design was modular
* It reduced the risk of a full design even when requirements evolved

🤔 **REFLECTION (senior signal):**  
This experience taught me that balancing **speed and quality** is not about choosing one—it's about sequencing them correctly: speed first for validated scope, then quality through iterative refinement.

🔥 **Strong closing line:**  
> The key was not compromising quality, but delivering in stages—first ensuring correctness for core use cases, then evolving the design safely as requirements matured.

***

# 3 — Disagreed but moved forward?

> ❓ Tell me about a time you disagreed with a design but moved forward anyway?

> One example was during a backend feature where we were designing how to retrieve data using SQL queries.

⚠️ **SITUATION:**  
A teammat proposed using a **single generalized query** that would retrieve all related data in one go, with the idea that it could be resued across multiple use cases.

I had concerns because this approach would:
* Fetch more data than needed
* Increase I/O and memory usage
* Potentially impact performance under scale

🎯 **TASK:**  
My goald was to ensure we made a design decision that balanced **maintainability and performance**, while still moving forward as a team.

🚀 **ACTION:**  
I first made sure I fully understood their reasoning and acknowledged the befefit of reusability.

Then I shared my perspective:
* Explained the performance impact of **over-fetching data**
* Highlighted how different use cases had different filtering needs
* Proposed an alternative approach using **purpose-specific queries** optimized for each use case

We had a healthy discussion and evaluated both approaches.

**Disagree & Commit:**  

In the end, the team decided to proceed with a **more generalized approach initially** to move faster.

Although it wasn't my preferred solution, **I committed to the decision:**
* Helped implement it cleanly
* Ensured proper indexing and query optimization where possible
* Monitored performance after release

🏆 **RESULT:**  
After rollout, we observed that for some high-traffic scenarios, the generalized query led to performance inefficiencies.

Because we had already discussed this trade-off, it was easier to:
* Revisit the design
* Refactor parths of the system into **more optimized, use-case-specific queries**

🤔 **REFLECTION:**  
This experience reinforced for me that it's important to **voice concerns clearly**, but once a decision is made, I fully commit and support the team's direction while continuing to learn from real-word outcomes.

🔥 **String closing line:**  
> I focus on influencing decisions with data and reasoning, but I'm equally committed to supporting the team's direction once a decision is made.

***

# 4 — Decisions under pressure?

> ❓ How do you make decisions under pressure?

> I focus on breaking down the problem quickly, prioritizing what matters most, and making decisions that are **practical, low-risk, and adaptable**.

**Example (Design Decision Under Time Pressure):**

⚠️ **SITUATION:**  
While working on the **inbound file processing system**, we needed to support multiple file versions quickly because new formats were being introduced.

There was pressure to deliver fast, but we didn't yet have a standardized way to handle versioning, and different teams were already implementing inconsistent solutions.

🎯 **TASK:**  NA


🚀 **ACTION:**  

**How I made decision under pressure:**  

**1. Simplify the decision space**  
Instead of over-analyzing many options, I narrowed it down to two clear approaches:
* Quick local fixes per service
* A structured versioning approach with shared design

**2. Balance short-term speed vs long-term impact**  
Under pressure, it's tempting to go with quick fixes. But I considered:
* Will this scale as more versions are added?
* Will this create duplication or technical debt?

I chose a **structured approach** even though it required slightly more upfront effort, because it would avoid repeated rework.

**3. Make the decision safe and incremental**  
To reduce risk, I:
* Ensured **backward compatibility**
* Allowed gradual adoption across services
* Avoided breaking existing consumers

This made the decision safer under time constraints.

**4. Align quickly and move forward**  
I communicated the approach clearly to other teams and focused on getting **just enough alignment to proceeed**, rather than waiting for perfect consensus.

🏆 **RESULT:**  
* Delivered version handling support in time
* Avoided fragmented implementations across services
* Created a scalable solution that made future changes easier

🤔 **REFLECTION:**  
I've learned that under pressure, good decisions come from **simplifying choices, focusing on long-term impact, and making changes that are safe to evolve**, rather than rushing into quick fixes that create bigger problems later.

🔥 **Strong closing line:**  
> Under pressure, I don't optimize for speed—I optimize for decisions that are fast to implement but also safe and scalable.

***

# 5 — Simplify a complex system?

> ❓ Tell me about a time you had to simplify a complex system?

> One example that stands out is when I simplified how our system handled **inbound files with multiple versions and formats** across services.

⚠️ **SITUATION:**  
We had a complex and fragmented system where multiple services processed inbound files, each with different versions and formats.

There was not standardized approach—each service implemented its own version-handling logic, which led to:
* Duplicated code
* Inconsistent behavior
* Difficulty onboarding new versions
* Increased maintenance overhead

🎯 **TASK:**  
I took ownership of simplifying this system by creating a **clean, scalable, and consistent approach** for handling versioned data.

🚀 **ACTION:**  
I focused on reducing complexity through structure and standardization:
* **Made versioning explicit:**  
  Introduced version metadata in the shared interface so version handling became a clear contract instead of being inferred
* **Separated Concerns:**  
  Designed a structured using a **Template Method patter:**  
   * Common processing logic centralized
   * Version-specific logic isolated
* **Eliminated duplications:**  
  Moved shared logic into a single flow instead of repeating it across services
* **Standardized across team:**. 
  Worked with multiple teams to align on a single approach
* **Ensured backward compatibility:**  
  Allowed gradual adoption without breaking existing systems

🏆 **RESULT:**  
* Significantly reduce code duplication
* Made the system easier to understand and maintain
* Simplified onboarding of new file versions
* Improved consistency across services

🤔 **REFLECTION:**  
This experience reinforced that simplifying a system isn't about removing functionality—it's about introducing the right abstractions and structure so complexity is managed in a predictable and scalable way.

🔥 **Strong closing line:**  
> I simplified the system by turning implicit, scattered logic into a clear, structured, and reusable design that scaled across teams.




