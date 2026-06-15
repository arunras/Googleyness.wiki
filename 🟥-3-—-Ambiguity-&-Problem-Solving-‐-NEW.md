# 1 — Unclear requirements?
> ❓ Tell me about a time requirements were unclear?  

⚠️ **Situation:**  
One example was when I was tasked with implementing a **Shipment Reporting feature** for our Transportation Management System.  

The business wanted visibility into shipment data through customizable reports, but the requirements were not well-defined. Different stakeholders had different expectations about filtering, report structure, and how the data should be presented. There was not detailed specification, and several requirements were based on assumption rather than documented business rules.  

🎯 **Task:**  
My responsibility was to deliver the feature while ensuring it met business needs and could be supported long-term.  

The challenge was balancing progress with the uncertainty around what users actually wanted.  

🚀 **Actions:**  
Rather than immediately implementing what I thought the requirements meant, I took a more structured approach:  
* I met with business stakeholders and users to understand their goals and reporting workflows.
* I documented use cases and walked through sample reports to uncover hidden assumptions.
* I created an initial design focused on the highest-priority reporting scenarios.
* Instead of waiting until the end, I delivered functionality incrementally and gathered feedback early.
* During reviews, we discovered that some stakeholder expectations differed form my initial understanding. Because we were validating continuously, we identified those gaps early before investing heavily in the wrong solution.
* I updated the deign and implementation based on the feedback and clarified acceptance criteria for future iterations.  

🏆 **Result:**  
We successfully delivered the reporting feature and met the core business requirements.  

More importantly, the project taught me that when requirements are ambiguous, it's critical to validate assumptions early and frequently rather than relying solely on initial discussions.  

As a result, I changed my approach on future projects by spending more time upfront on requirement clarification examples, and stakeholder alignment before committing to a full implementation.  

✅ **Reflect:**  
The biggest lesson was that unclear requirements are often a communication problem, not a technical problem. I've learned to reduce ambiguity early through examples, prototypes, and frequent stakeholder feedback rather than assuming everyone shares the same understanding.  

🔥 **Strong Google-Style Closing:**  
> What I'm most proud of is not that I eventually delivered the feature, but that I adapted my process. The experience made me much better at identifying ambiguity early and creating alignment before significantly engineering effort is invested.

---
**Likely Follow-Up Questions**  

✅ **F1: What specifically was unclear?**  

The reporting requirements, filtering behavior, and expected output formats. Different stakeholders had different interpretations of what the report should show.  

---

✅ **F2: What mistake did you make?**  

I initially started implementing based on my understanding before validating enough examples with users. That led to some rework and taught me to clarify requirement much earlier.  

---

✅ **How would you handle it differently?**  

I would create sample outputs, review edge cases upfront, and establish explicit acceptance criteria before starting development.  

---

✅ **How much rework was required?**  

Some reporting logic and filtering behavior had to be adjusted, but because we reviewed incrementally, we caught the gaps early and avoided a much larger redesign later.

---

This story can answer:  
* Tell me about a time requirements were unclear?
* Tell about a failure?
* Tell me about a mistake?
* Tell me about a project that didn't go as planned?
* Tell me about a time you changed your approach?
* Tell em about a lesson you learned the hard way?

which makes it one of your highest-value behavioral storis.

> [!TIP]
> This is one of your strongest stories because **Shipment Reporting Project** naturally demonstrates ambiguity, stakeholder management, learning, and execution. 

***

# 2 — Unclear solution?  
> ❓ How do you approach problems with no clear solution?  

When I encounter a problem with no clear solution, I focus on reducing ambiguity step by step rather than trying to find the perfect answer immediately.  

My approach is usually:  
1. **Understand the problem deeply**  
   * Clarify the goals, constraints, and success criteria.
   * Separate facts from assumption.
2. **Break the problem into smaller pieces**  
   * Large ambiguous problems are usually easier to solve once they're decomposed into smaller decisions.  
3. **Evaluate options and trade-offs**  
   * I rarely assume there's one perfect solution.
   * Instead, I compare alternatives based on scalability, complexity, risk, and business impact.
4. **Validate early**  
   * If uncertainty remains, I prefer small experiments, prototypes, or incremental delivery to gather data before committing fully.
5. **Continuously adjust**  
   * As new information becomes available, I refine the approach rather than becoming attached to an initial solution.

---

🚀 **Example:**  

A good example was when I working on **Inbound File Versioning** initiative.  

We needed to support multiple versions of inbound files from external partners, but there wasn't an established approach for handling version evolution across services.  

The problem was ambiguous because:  
* Different teams had different implementations.
* There wasn't a clear industry standard that fit our use case.
* We needed backward compatibility while supporting future growth.  

Instead of immediately proposing a solution, I first analyzed existing implementations and identified common patterns and pain points.  

I then evaluated several approaches, including keeping version handling within each service versus introducing a standardized version-aware framework.  

After discussing trade-offs with multiple teams, we aligned on a common strategy that balanced flexibility and consistency.  

The result was a scalable solution that reduced duplication, improved consistency, and simplified onboarding of future file versions.

✅ **What I learned:**  
That experience reinforced that solving ambiguous problems is often less about finding the perfect answer, and more about creating enough clarity to make the next good decision. 

🔥 **Strong Closing Line:**  
> When there's no clear solution, my goal is to turn uncertainty into a series of manageable decisions and use data, feedback, and iteration to converge on the best outcome.

---

> [!TIP]
> ⭐ Why this answer is strong for Google  
> It demonstrates:  
> * Structured thinking
> * Handling ambiguity
> * Trade-offs analysis
> * Collaboration
> * Iterative problem solving
> These are the traits Google looks for in senior engineers.

***

# 3 — Incomplete Data?  
> ❓ Describe a time you had to make a decision with incomplete data?

⚠️ **Situation:**  
While working on a **Shipment Reporting feature**, the business wanted reporting capabilities for shipment data, but the requirements were still evolving.  

Different stakeholders had different expectations around filters, report structure, and the metrics they wanted to see. We had a delivery deadline approaching, but we didn't have complete agreement on all the reporting requirements.  

🎯 **Task:**  
As one of engineers responsible for the solution, I had to decide how to proceed without waiting for every requirement to be finalized.  

The risk was that waiting for perfect clarity would delay delivery, while moving too quickly could result in building the wrong solution.  

🚀 **Action:**  
I decides to focus on the information that was already clear and build around the highest-confidence requirements.  

* I worked with stakeholders to identify the core reporting use cases that everyone agreed on.
* I designed the solution to be flexible enough to accommodate future enhancements without requiring major redesign.
* I explicitly documented assumptions and shared them with stakeholders to ensure visibility.
* Instead of delivering everything at once, I proposed an incremental approach where we could gather feedback as functionality became available.
* As new information emerged, we refined the reporting logic and added additional capabilities.  

🏆 **Result:**  
We delivered the initial reporting functionality on schedule and provided immediate value to users.  

Because the architecture allowed for extension, we were able to incorporate new requirements later without significant rework.  

The project reinforced that when information is incomplete, it's often better to make a well-reasoned decision with the available data than to wait indefinitely for perfect certainty.  

✅ **What I Learned**  
> I've learned that in software engineering, complete information is rare. The key is to identify what is known, make assumptions explicit, minimize risk through incremental delivery, and be prepared to adjust as new information becomes available.  

🔥 **Strong Google-Style Closing**  
> Rather than waiting for perfect information, I focus on making the best decision possible with the data available, while  designing the solution so it can adapt as we learn more.  

---

**Likely Google Follow-UP Questions**  

✅ **F1: What assumption did you make?**  
> That is the agreed-upon reporting use cases represented the highest business value and would remain stable even if additional requirements emerged.  

✅ **F2: What if your assumptions had been wrong?**  
> That's why I documented them, validated them with stakeholders, and designed the solution to be extensible. The goal was to reduce the cost of being wrong.

✅ **F3: Why didn't you wait for complete requirements?**  
> Waiting would have delayed delivery and still wouldn't guarantee complete certainty. The business needed value sooner, so incremental delivery was the lower-risk option.

✅ **What trade-off did you make?**  
> I prioritized core functionality and deferred less critical features until we had more clarity form users.



---

> [!TIP]
> This is a classic **Google behavioral question.** They want to see whether you can mek progress despite uncertainty, not whether you always have perfect information.  
> 
> Your **Shipment Reporting story** works very well because requirements were evolving and you had to make decisions before having all the answers.