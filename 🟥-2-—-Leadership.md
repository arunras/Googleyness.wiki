# 1. Mentored someone?
> ❓ Tell me about a time you mentored someone?  

Sure - one example that stands out is when I mentored a junior developer on our backend team who was new to Java and backend system design.  

⚠️ **Situation:**  
They were assigned to work on a backend feature in a Spring Boot service, but I noticed they were struggling with structuring the code properly. Most of their implementation was working, but it lacked separation of concerns, had tightly coupled logic, and was becoming difficult to maintain.  

🎯 **Task:**  
My goad was not only to help them complete the task but also to improve their understanding of **clean code** practices, backend design principles, and how to think in terms of **scalable systems**.  

🚀 **Action:**  
Instead of directly refactoring their code, I started by reviewing it with them and asking guiding questions like:  
* What would happen if this logic growths in the future?
* How would you test this component independently?  

Then I walked them through how we typically structure Spring Boot applications using layered architecture - separating **controllers, services, and business logic**.  

I also introduced them to concepts like:  
* Writing **clean** and **maintainable** code
* Keeping services loosely coupled
* Basic performance considerations when designing backend flows  

To make it practical, I paired with them on a refactoring of their feature and showed how we could improve **readability** and **maintainability** without changing **functionality**.  

🏆 **Result:**  
Over time, I saw a noticeable improvement in their coding style and design thinking. In subsequent tasks, they started structuring code more cleanly and asking better design-related questions.  

It also reduced the amount of reword needed in code reviews, and they became more confident working independently.  

For me, it was rewarding because I was able to help someone grow technically while also improving the overall code quality for the team.

___

# 2. Lead Project without Authority?
> ❓ Tell me about a time you led project without formal authority?

Sure — one example that stands out is when I led an effort to refactor a legacy backend system to improve maintainability and scalability.

⚠️ **Situation:**  
We had a legacy Java-based service that had grown over time and became difficult to maintain. The codebase had tightly coupled components, large classes with mixed responsibilities, and inconsistent patterns. This was slowing down development, increasing bugs, and making onboarding new engineers difficult.  
There wasn't a formal initiative to address it, but the impact was becoming more visible across the team.  

🎯 **Task:**  
Although I wasn't officially assigned to lead this effort, I took ownership of driving a refactoring initiative to modernize the codebase while ensuring it didn't disrupt ongoing feature development.  

🚀 **Actions:**  
I started by identifying key pain points and areas with the highest impact—such as modules with frequently changes or high defect rates.  

Then I:
* Proposed a gradual refactoring strategy instead of a full rewrite to reduce risk.
* Introduced modern design patterns like separation of concerns, layered architecture, and cleaner service abstractions.
* Broke down the work into smaller, manageable tasks that could be picked up alongside feature work.
* Defined coding guidelines and best practices for consistency across team.
* Led design discussions and code reviews to ensure alignment and maintain quality.

Since I didn't have formal authority, I focused on influencing through:
* Demonstrating improvements with small refactored modules.
* Explaining long-term benefits like reduced complexity and faster development.
* Collaborating closely with teammate and incorporating there feedback.  

🏆 **Result:**  
Over time, the codebase became significantly more modular and maintainable. It reduced the complexity of key components, improved code readability, and made it easier to add new features. It also reduced rework during code reviews and improved overall development velocity. New team members were able to onboard faster because of the improved structure.  

This experience helped me demonstrate leadership by driving long-term technical improvements without needing formal authority.

===

✅ **Follow Up 1: How did you avoid slowing down feature delivery?**  

I was very intentional about ensuring that refactoring didn't block feature delivery.  

First, I avoided a large-scale rewrite, and instead I took incremental approach. We refactored only the parts of the code that were actively being worked on or causing the most issues. This way, improvements were made alongside feature development rather than as a separate effort.

Second, I broke the refactoring work into small, manageable tasks that could be completed within regular development cycles. This made it easier for the team to adopt changes without impacting timelines.  

Third, I introduced a **'refactoring-as-you-go'** mindset, where whenever someone touched a pieces of code, they would improve its structure while implementing the feature-without expanding the scope unnecessarily. 

I also ensured we had **clear guidelines and patterns**, so developers didn't spend extra time deciding how to refactor-they could follow consistent approaches. 

Finally, I aligned with the team and stakeholders on priorities, making sure we focused refactoring efforts on high-impact areas that would actually reduce future development time. 

As a result, we were able to improve the codebase progressively without delaying feature delivery, and in many cases, it actually sped up development by reducing rework and complexity. 

___

# 3. Influenced cross-team decision?
> ❓ Describe a situation where you influenced cross-team decision?

⚠️ **Situation:**  
Our system processed **Inbound Files** through a shared Transformer interface owned by the Platform team. These inbound files had multiple versions with slightly different formats-newer versions typically added more fields, but there was a lot of overlap.  

However, the Transformer interface did not expose the version of the inbound file. As a result, downstream services had to infer version or implement separate logic paths, which led to duplicated code, inconsistent handling, and reduce maintainability.  

🎯 **Task:**  
As a consumer of this interface, I wanted to improve code quality and reduce duplication by applying a more structure design. However, that required a change from the Platform team, so I needed to influence a cross-team decision.  

🚀 **Action:**  
I started by clearly identify the problem and its impact:
* Duplicate logic across multiple services
* Difficulty maintaining code as new versions were introduced
* Increased risk of inconsistencies and bugs

Then I proposed a solution:
* Enhance the Transformer interface to include explicit version metadata for inbound files
* Use that version information on the consumer side to implement a **Template Method Design Pattern**, where shared logic is centralized and version-specific behavior is handled in a structured way.

To influence the Platform team, I:
* Documented the current challenges with concrete examples
* Showed how the proposed change would simplify consumer implementations and improve maintainability across teams
* Highlighted that this was a **low-impact-change** to the interface with high downstream benefits
* Engaged in discussions to understand their concerns and incorporated their feedback  

I framed the discussion around **system-wide benefits**, not just my team's benefits.  

🏆 **Result:**  
The Platform team agreed to enhance the Transformer interface to include version information. This enabled us to implement a cleaner design using the **Template Method Pattern**, significantly reducing duplicate code and improving maintainability.  

Overtime, this approach made it easier to support new file versions with minimal changes, and other teams benefited from the improved interface as well.  

More importantly, it established a better contract between platform and consumer teams, making future integrations more scalable and consistent.

___

# 4. Drive alignment across teams?
> ❓ Give me an example of when you drove alignment across teams?  

Sure - one example was when I drove alignment between the Platform team and multiple consumer teams around improving how we handled inbound file processing in our system.

⚠️ **Situation:**  
We had a shared Transformer interface owned by Platform team that processed Inbound Files for multiple downstream services. However, the interface did not expose version information. Each consumer team was independently trying to handle versioning in their own way, which led to duplicated logic, inconsistent handling, and maintenance overhead.  

Different teams had difference opinions - some wanted to keep logic local for flexibility, while others wanted a centralized solution for consistency.  

🎯 **Task:**  
Although I was on the consumer side, I took ownership of driving alignment because the lack of standardization was impacting multiple teams and creating long-term technical debt.  

🚀 **Action:**  
I started by gathering inputs from all stakeholders - Platform and consumer teams - to understand their concerns and constraints.  

Then I:  
* Documented the current issue with concrete examples of duplication and inconsistencies.
* Highlighted the impact on maintainability and new version onboarding complexity across team.
* Proposed a solution where the Platform team would expose **explicit version metadata** in the Transformer interface.
* On the consumer side, we would use that version information to implement a cleaner design using the **Template Method Pattern**, ensuring share logic with version-specific behavior handled properly.  

To drive alignment, I focused on:  
* Framing the problem as a **system-wide contract issue**, not a single-team problem.
* Emphasizing **low risk and backward compatibility** of the proposed change.
* Ensuring each team's concerns were acknowledged and incorporated into final design.  

I also facilitated discussions between teams to resolve concerns around interface stability and ownership boundaries.  

🏆 **Result:**  
We reached alignment across teams on enhancing the interface to include version metadata. This enabled consumers to simplify their logic, eliminate duplication, and adopt a more structured design approach.  

Over time, this improved consistency across services and reduced the effort required to support new file versions, since the responsibility was clearly defined at the right layer.  

===

✅ **FollowUp: How did you ensure all teams agreed?**  

I focused on creating alignment through transparency, data, and inclusion rather than trying to push to decision.  

**First**, I made sure all stakeholders were involved early. I spoke with both the Platform team and consumer teams to understand their perspectives - some were concerned about interface stability, while others prioritized flexibility or simplicity on their side.  

**Then**, I reframed the discussion around shared goals - like maintainability, consistency, and scalability across the system - so it wasn't seen as one team's preference over another.  

To make the decision objective, I:
* Documented current challenges like duplicated logic and inconsistencies.
* Provided concrete examples showing how different teams were solving the same problems differently.
* Outlined solution options with clear **trade-offs**, including risks and impact.  

I also ensured the proposed change was:  
* Low risk (additive and backward compatible)
* Incremental (teams could adopt it at their own pace)  

Instead of forcing alignment, I facilitated discussions where teams could ask questions, raise concerns, and see how their input was incorporated. This helped build trust and ownership in the solution.  

Finally, I confirmed alignment by summarizing the agreed approach, next steps, and ensuring there were no unresolved concerns before moving forward.  

By making the process collaborative and data-driven, teams felt heard and were comfortable committing to the decision.  

My goal wasn't just agreement, but ensuring everyone understood the **WHY** and felt confident in the decision.

___

# 5. People don't agree with your direction?
> ❓ How to you handle situation where people don't agree with your direction?  

When people don't agree with my direction, I treat it as a signal that either the trade-offs are not clear or we're optimizing for different priorities. My goal is not to convince immediately, but to reach the best decision for the system.  

**First**, I made sure I fully understand their concerns. I asked questions to clarify what they are optimizing for - whether it's delivery speed, simplicity, performance, or maintainability. This helps ensure the disagreement is about the same problem, not different assumptions.  

**Then**, I shift the conversation from opinions to **data-driven** and **trad-offs**. I try to bring objective inputs such as performance impact, scalability implications, or design complexity. If it's a backend scenario I may loo at things like **query execution plans, latency, or system load** to ground the discussion.  

If there are still multiple valid approaches, I propose a structured comparison or small experiment, so we can validate assumptions instead of debating them.  

At the same time, I stay open to changing my own view if I realize their approach is better after evaluating the trade-offs, I adopt it.  

Ultimately, if a decision is made even if it's not my preferred option. I full commit to it and focus on making it successfully. My priority is always the best outcome for the team and system, not being right.

___



