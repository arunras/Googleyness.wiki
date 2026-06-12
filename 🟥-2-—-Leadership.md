# 1.1. Tell me about a time you mentored someone? - Story 1
Sure — one example that stands out is when I mentored a junior developer on our backend team who was new to Java and backend system design.

⚠️ **Situation:**  
They were assigned to work on a backend feature in a Spring Boot service, but I noticed they were struggling with structuring the code properly. Most of their implementation was working, but it lacked separation of concerns, had tightly coupled logic and was becoming difficult to maintain.

📚 **Task:**  
My goal was not only to help them complete the task but also to improve their understanding of clean code practices, backend design principles, and how to think in terms of scalable systems.

🚀 **Action:**  
Instead of directly refactoring their code, I started by reviewing it with them and asking guiding questions like:
* What would happen if this logic growths in the future?
* How would to test this component independently?

Then I walked them through how we typically structure String Boot applications using layered architecture—separating controllers, services, and business logic.

I also introduced them to concepts like:
* Writing clean and maintainable code
* Keeping services loosely coupled
* Basic performance considerations when designing backend flows

To make it practical I paired with them on a refactor of their feature and showed how we could improve readability and maintainability without changing functionality.

🏆 **Result:**  
Over time, I saw a noticeable improvement in their coding style and design thinking. In subsequent tasks, they started structuring code more cleanly and asking better design-related questions.

It also reduced the amount of rework needed in code reviews, and they became more confident working independently.

For me, it was rewarding because I was able to help someone grow technically while also improving the overall code quality of the team.


## 1.2. Tell me about a time you mentored someone? - Story 2
Sure — another example is when I mentored a mid-level engineer on improving the performance and scalability of a backend service.

⚠️ **Situation:**  
We had a Spring Boot service that was experiencing latency issues under higher load. A mid-level engineer was assigned to optimize it, but they were mainly focusing on surface-level fixes like minor code changes, without addressing the underlying bottlenecks.

🎯 **Task:**  
My goal was to help them not only resolve the immediate performance issue, but also build a deeper understanding of how to approach performance tuning and system design in a structured way.

🚀 **Action:**  
I started by guiding them to think in terms of **end-to-end** behavior rather than isolated code changes. We worked together to:
* Break down the request flow and identify potential bottlenecks
* Analyze database queries, including execution plans and indexing strategy
* Evaluate whether parts of the workflow could be optimized or decoupled

Instead of giving answers directly, I asked question like:
* Where do you think the system spends the most time?
* What metrics would help us validate that?

We then introduces a more structured approach:
* Added metrics and logging to identify slow components
* Optimized SQL Queries to reduce unnecessary data retrieval
* Introduced caching for frequently accessed data
* Evaluate asynchronous processing for non-critical paths 

To scale the impact, I later shared these learning with the team through a session on performance tuning best practices, including how to analyze bottlenecks and use data to guide decisions.

🏆 **Result:**  
The service latency improved significantly under load, and the engineer developed a much stronger understanding of performance optimization and system-level thinking.

More importantly, the practices we introduced—like using metrics, analyzing execution plans, and designing for scalability—were adopted by the broader team, leading to more proactive performance considerations in future projects.

## 2.1. Tell me about a time you led a project without formal authority? - Story 1
Sure — one example that stands out is when I led the redesign of a backend data processing workflow to improve performance and scalability.

⚠️ **Situation:**  
We had a Spring Boot—based service that was experiencing performance issues as data volume increased. Multiple teams depended on this service, but there wasn't a clear owner driving a long—term solution, most efforts were focused on short-term fixes.

🎯 **Task:**  
Although I wasn't the formal lead, I took initiative to drive a more scalable solution because the issue was impacting multiple use cases and would continue to grow.

🚀 **Action:**  
I started by analyzing the system end-to-end reviewing request flows, database queries, and identifying bottlenecks. I documented the key issues, such as inefficient data retrieval patterns and synchronous processing that didn't scale well.

Then I:
* Proposed a redesign of the workflow, including optimizing SQL queries and introducing asynchronous processing where appropriate.
* Socialized the design with different stakeholders and incorporated their feedback
* Broke down the work into smaller tasks and helped coordinate efforts across team members
* Led design discussions to align on trade-offs and ensure everyone was on the same page
* Mentored team members during implementation to maintain consistency in design and code quality

Since I didn't have formal authority, I focused on influencing through clear communication, data, and collaboration rather than directing people.

🏆 **Result:**  
The redesigned solution significantly improved system performance and scalability. We reduced latency under load and made the system more resilient. The approach was also adopted in similar across a team.

More importantly, the initiative helped establish better practices around performance optimization and proactive system design, and I was recognized as a go-to person for driving such improvements.

## 2.2. Tell me about a time you led a project without formal authority? - Story 2
Sure — one example that stands out is when I led an effort to refactor a legacy backend system to improve maintainability and scalability. 

⚠️ **Situation:**  
We had a legacy Java-based service that had grown over time and became difficult to maintain. The codebase had tightly coupled components, large classes with mixed responsibilities, and inconsistent patterns. This was slowing down development, increasing bugs, and making onboarding new engineers difficult.

There wasn't a formal initiative to address it, but the impact was becoming more visible across the team.

🎯 **Task:**  
Although I wasn't officially assigned to lead this effort, I took ownership of driving a refactoring initiative to modernize the codebase while ensuring we didn't disrupt ongoing feature development.

🚀 **Action:**  
I started by identifying key pain points and areas with the highest impact—such as modules with frequent changes or high defect rates.

Then I:
* Proposed a gradual refactoring strategy instead of a full rewrite to reduce risk
* Introduced modern design patterns like separation of concerns, layered architecture, and cleaner service abstractions
* Defined coding guidelines and best practices for consistency across the team
* Broke down the work into smaller, manageable tasks that could be picked up alongside feature work
* Led design discussions and code reviews to ensure alignment and maintain quality

Since I didn't have formal authority, I focused on influencing through:
* Demonstrating improvements with small refactored modules
* Explaining long-term benefits like reduced complexity and faster development
* Collaborating closely with teammates and incorporating their feedback.

🏆 **Result:**  
Over time, the codebase became significantly more modular and maintainable. We reduce the complexity of key components, improved code readability, and made it easier to add new features.

It also reduced rework during code reviews and improved overall development velocity. New team members were able to onboard faster because of the improved structure.

More importantly, the team adopted these patterns going forward, which helped prevent similar issues from recurring.

This experience helped me demonstrate leadership by driving long-term technical improvements without needing formal authority.

## 2.2.1 Follow Up - How did you avoid slowing down feature delivery?
I was very intentional about ensuring that refactoring didn't block feature delivery.

First, I avoided a large-scale rewrite and instead took an incremental approach. We refactored only the parts of the code that were actively being worked on or causing the most issues. This way, improvements were made alongside feature development rather than as a separate effort.

Second, I broke the refactoring work into small, manageable tasks that could be completed within regular development cycles. This made it easier for the team to adopt changes without impacting timelines.

Third, I introduced a **'refactoring-as-you-go' mindset**, where whenever someone toughed a piece of code, they would improve its structure while implementing the feature—without expanding the scope unnecessarily.

I also ensured we had **clear guidelines and patterns**, so developers didn't spend extra time deciding how to refactor—they could follow consistent approaches.

Finally, I aligned with the team and stakeholders on priorities, making sure we focused refactoring efforts on high-impact areas that would actually reduce future development time.

As a result, we were able to improve the codebase progressively without delaying feature delivery, and in many cases, it actually sped up development by reducing complexity and rework.

## 2.2.2 Follow Up - How did you avoid slowing down feature delivery?
I prioritized refactoring based on impact and risk, rather than trying to clean up everything at once.

First, I focused on **high-change area**—modules that were frequently modified. These tend to create the most friction during development and are more likely to introduce bugs, so improving them gives immediate value.

Second, I looked at **pain point** from the team, such as parts of the code that were difficult to understand, causing repeated issues in code reviews, or slowing down feature development.

Third, I considered **performance and reliability hotspots**—areas where inefficient logic or poor design was impacting system performance or stability.

I also aligned refactoring efforts with **active feature work**. If a team member was already working in a specific module, we prioritized refactoring that part to avoid extra overhead and minimize context switching.

Additionally, I kept refactoring tasks **small and incremental**, so they could be completed within normal development cycles without disrupting delivery timelines.

Overall, my approach was to prioritize areas where refactoring would reduce complexity, improve developer productivity, and have a clear, immediate impact on the system.

## 2.2.3 Combined - Tell me about a time you led a project without formal authority?
Sure — one example that stands out is when I led and effort to refactor a legacy backend system to improve maintainability and scalability.

⚠️ **Situation:**  
We had a legacy Java-based service that had grown over time and become difficult to maintain. It had tightly coupled components, large classes with mixed responsibilities, and inconsistent patterns. This was slowing down development, increasing bugs, and making onboarding difficult. Although there wasn't a formal initiative to fix it, the impact was clear across the team.

🎯 **Task:**  
Even though I wasn't officially assigned to lead it, I took ownership of driving a refactoring effort while ensuring we didn't slow down on going feature delivery.

🚀 **Action:**  
I started by identifying high-impact areas—modules with frequent changes, high defect rates, and performance bottlenecks. I also considered team pain points, like code that was hard to understand or repeatedly flagged in reviews.

Instead of proposing a full rewrite, I introduced a gradual, increment refactoring approach. We focused on improving code as part of ongoing feature work rather than as a separate effort.

To make this effective, I:
* Defines clear coding guidelines and design patterns for consistency
* Broke refactoring work into small, manageable tasks
* Encouraged a "refactor-as-you-go" mindset when working on existing code
* Prioritized areas aligned with active development, to minimize overhead
* Led design discussions and code reviews to ensure adoption and quality

Since I didn't have formal authority, I focused on influencing through:
* Demonstrating improvements with small, tangible examples
* Explained trade-offs and long-term benefits
* Collaborating closely with teammates and incorporating their feedback

🏆 **Result:**  
Over time, the codebase became significantly more modular and maintainable. We reduced complexity in key areas, improved code readability, and made it easier to add new features.

More importantly, this approach didn't slow us down—in fact, it improved development velocity noticeably by reducing rework and making code easier to understand. Code reviews became more efficient, and onboarding new engineers was smoother.

More broadly, the team adopted these practices going forward, which helped prevent similar issues and improved overall engineering quality.

## 3. Describe a situation where you influenced cross-team decisions?
Sure — one example that stands out is when I influenced a cross-team around improving the performance of a shared backend service.

⚠️ **Situation:**  
We had a Spring Boot-based service that was used by multiple teams, and as usage increased, we started seeing latency and scalability issues. Different teams had different opinions on how to address it—some preferred quick fixes like caching at the client side, while others suggested making changes within the service itself.

Because the service was shared, any change required alignment across teams.

🎯 **Task:**  
Although I wasn't the formal owner of all these teams, I took initiative to help drive a solution that would address the root cause and scale effectively for all consumers.

🚀 **Action:**  
I started by analyzing the system end-to-end and identifying the main bottlenecks—especially around inefficient SQL queries and synchronous processing patterns.

Then I:
* Documented the problem clearly with data, including latency patterns and areas of inefficiency
* Outlined multiple solution options with **trade-offs** (e.g. cline-side caching vs backend optimization vs asynchronous processing)
* Facilitated discussions with different teams to understand their constraints and priorities
* Proposed a balanced solution, combining backend query optimization and selective caching, rather than relying on short-term fixes

To align everyone, I focused on:
* Framing the discussion around shared goals (performance, scalability, reliability)
* Using data instead of opinions
* Incorporating feedback so each team felt their concerns were addressed

🏆 **Result:**  
We reached alignment on the proposed approach and implemented backend optimizations along with targeted caching. This significantly improved system performance and provided a scalable solution for all teams.

More importantly, it established a better pattern for cross-team decision-making—focusing on data, trade-offs, and shared outcomes rather than isolated optimizations. 

## 3.1 Version Needed - Describe a situation where you influenced cross-team decision?
Sure — one example that stands out is when I influenced a cross-team decision involving how inbound data was handled across services.

⚠️ **Situation:**  
Our system processed inbound files through a shared Transformer interface owned by the Platform team. These files had multiple versions with slightly different formats—newer versions typically added more fields, but there was a lot of overlap.

However, the Transformer interface did not expose the version of the inbound file. As a result, downstream services had to infer the version or implement separate logic paths, which led to duplicated code, inconsistent handling, and reduce maintainability.

🎯 **Task:**  
As a consumer of this interface, I wanted to improve code quality and reduce duplication by applying a more structured design. However, that required a change from the Platform team, so I needed to influence a cross-team decision.

🚀 **Action:**  
I started by clearly identify the problem and it's impact:
* Duplicate logic across multiple services
* Difficulty maintaining code as new versions were introduced
* Increased risk of inconsistencies and bugs

Then I proposed a solution:
* Enhance the Transformer interface to include explicit version metadata for inbound files
* Use that version information on the consumer side to implement a **Template Method Design Pattern**, where shared logic is centralized and version-specific behavior is handled in a structured way

To influence the Platform team, I:
* Documented the current challenges with concrete examples
* Showed how the proposed change would simplify consumer implementations and improve maintainability across teams
* Highlighted that this was a **low-impact-change** to the interface with high downstream benefits
* Engaged in discussions to understand their concerns and incorporated their feedback

I framed the discussion around **system-wide benefits**, not just my team's benefits.

🏆 **Result:**  
The Platform team agreed to enhance the Transformer interface to include version information. This enabled us to implement a cleaner design using the Template Method pattern, significantly reducing duplicate code and improving maintainability.

Over time, this approach mad it easier to support new file versions with minimal changes, and other teams benefited from the improved interface as well.

More importantly, it established a better contract between platform and consumer teams, making future integrations more scalable and consistent.

## 3.1.1 Follow UP - What pushback did you get?
Yes — there were a few valid concerns from the Platform team.

First, they were concerned about **Interface Stability**. Since the Transformer interface was widely used, they wanted to avoid any change that might introduce backward compatibility risks or force changes across multiple consumers.

Second, they felt that exposing version information might **increase responsibility on the platform layer**, whereas their original design intentionally kept the interface generic and stateless.

Third, there was a concern about scope creep—they wanted to ensure we weren't adding consumer—specific logic into a shared platform interface.

**How I addressed it:**  
I addressed these concern one by one.

For backward compatibility, I clarified that the change was additive only—we were not modifying existing behavior, just enriching the response with optional metadata, so existing consumers would not be impacted.  

For responsibility concerns, I explained that we were not shifting logic to the platform layer, but simply exposing already-available metadata (version information) that was implicitly known but not surfaced.

For scope concerns, I aligned on the principle that the platform should provide **clean, minimal, and meaningful contracts**, and in this case, version is a fundamental attribute needed fro correct downstream processing—not business logic.

I also shared concrete examples of duplication and maintenance issues downstream, which helped demonstrate that the lack of versioning was already causing hidden complexity.

**Result:**  
Once we aligned on these points, they were comfortable moving forward with the change, especially since it was low-risk and backward compatible.

## 3.1.2 Follow UP - Why didn't you solve it only on your side?
That's a good question — and I did consider a local workaround initially.

I could have tried to infer the file version on the consumer side or build separate parsing logic per version within our service. However, I avoided that approach for a few key reasons.

First, it would have led to duplicate logic across multiple consumers. Since several services were using the same Transformer interface, each team would have ended up implementing their own version-detection logic, which would quickly become inconsistent and hard to maintain.

Second, version inference would have been **error-prone and fragile**. Without explicit version metadata, we would have been relying on heuristics or field presence checks, which would easily break as new versions were introduced.

Third, it would have created **long-term technical debt.** "Every time new file version was added, all consumers would need to update their logic independently, increasing coordination overhead and risk of bugs.

From a design perspective, I felt the right approach was to push the responsibility to the right abstraction layer. The platform layer was already aware of the file version internally, so exposing it as part of the contract made the system cleaner and more reliable.

By making a small change upstream, we were able to:
* Eliminate duplication across services
* Centralize version awareness
* enable a cleaner Template Method based design pattern on the consumer side

So while a local fix was possible, it would have been a short-term workaround that increased long-term complexity.

## 3.1.3 Follow UP - How did you ensure backward compatibility?
That was an important concern, especially since the Transformer interface was used by multiple downstream services, so we had to make sure we didn't break existing consumers.

To ensure backward compatibility, we made the change strictly additive and non-breaking.

First, we added the version field as optional metadata in the Transformer response, without modifying or removing any existing fields. This ensured that all current consumers could continue working without any changes.

Second, we designed the implementation so that existing consumers would default to the current behavior if they did not explicitly use the version information. In other words, the system behavior remained identical unless a consumer opted to use the new field.

Third, we validated the change through:
* Backward compatibility testing using existing integration test suites
* Verifying multiple existing consumers agains the updated interface
* Ensuring no change in payload structure or contract expectations for older version

We also coordinated with downstream teams to do a staged rollout, so we could monitor for any unexpected issues before wider adoption.

Because the change was purely additive and fully backward compatibility, existing consumers were unaffected, while new consumers like me could start leveraging the version information immediately.

## 4. How do you handle situation where people don't agree with your direction?

When people don't agree with my direction, I treat it as a signal that either the trade-offs are not clear or we're optimizing for different priorities. My goal is not to convince immediately, but to reach the best decision for the system.

First, I make sure I fully understand their concerns. I ask questions to clarify what they are optimizing for—whether it's delivery speed, simplicity, performance, or maintainability. this helps ensure the disagreement is about the same problem, not different assumptions.

Then I shift the conversation from opinions to **data and trade-offs**. I try to bring objective inputs such as performance impact, scalability implications, or design complexity. If it's a backend scenario I may look at thing like query execution plans, latency, or system load to ground the discussion.

If there are still multiple valid approaches, I propose a structured comparison or small experiment, so we can validate assumptions instead of debating them.

At the same time, I stay open to changing my own view. If realize their approach is better after evaluating the trade-offs, I adopt it.

Ultimately, if a decision is made even if it's not my preferred option, I fully commit to it and focus on making it successfully. My priority is always the best outcome for the team and system, not being right.

## 5. Give me an example of when you drove alignment across teams?
Sure — one example was when I drove alignment between the Platform team and multiple consumer teams around improving how we handled inbound file processing in our system.

⚠️ **Situation:**  
We had a shared Transformer interface owned by Platform team that processed inbound files for multiple downstream services. However, the interface did not expose file version information. Each consumer team was independently trying to handle versioning in their own way, which let to duplicated logic, inconsistent parsing, and maintenance overhead.

Different teams had different opinions—some wanted to keep logic local for flexibility, while others wanted a centralized solution for consistency.

🎯 **Task:**  
Although I was on the consumer side, I took ownership of driving alignment because the lack of standardization was impacting multiple teams and creating long-term technical debt.

🚀 **Action:**  
I started by gathering inputs from all stakeholders—Platform and consumer teams—to understand their concerns and constraints.

Then I:
* Documented the current issue with concrete examples of duplication and inconsistencies
* Highlighted the impact on maintainability and onboarding complexity across teams
* Proposed a solution where the Platform team would expose **explicit version metadata** in the Transformer interface
* On the consumer side, we would use that version information to implement a cleaner design using the **Template Method pattern**, ensuring shared logic with version-specific behavior handled properly.

To drive alignment, I focused on:
* Framing the problem as a **system-wide contract issue**, not a single-team problem
* Emphasizing **low risk and backward compatibility** of the proposed change
* Ensuring each team's concerns were acknowledged and incorporated into final design

I also facilitated discussions between teams to resolve concerns around interface stability and ownership boundaries.

🏆 **Result:**  
We reached alignment across teams on enhancing the interface to include version metadata. This enabled consumers to simplify their logic, eliminate duplication, and adopt a more structured design approach.

Over time, this improved consistency across services and reduced the effort required to support new file versions, since the responsibility was clearly defined at the right layer.

## 5.1. Follow Up - How did you ensure all teams agreed?
I focused on creating alignment through transparency, data, and inclusion rather than trying push to decision.

First, I made sure all stakeholders were involved early. I spoke with both the Platform team and consumer teams to understand their perspectives—some were concerned about interface stability, while others prioritized flexibility or simplicity on their side.

Then I reframed the discussion around shared goals—like maintainability, consistency, and scalability across the system—so it wasn't seen as one team's preference over another.

To make the decision objective, I:
* Documented current challenges like duplicated logic and inconsistencies
* Provided concrete examples showing how different teams were solving the same problem differently
* Outlined solution options with clear **trade-offs**, including risks and impact

I also ensured the proposed change was:
* Low risk (additive and backward compatible)
* Incremental (teams could adopt it at their own pace)

Instead of forcing alignment, I facilitated discussions where teams could ask questions, raise concerns, and see how their input was incorporated. This helped build trust and ownership in the solution.

Finally, I confirmed alignment by summarizing the agreed approach, next steps, and ensuring there were no unresolved concerns before moving forward.

By making the process collaborative and data-driven, teams felt heard and were comfortable committing to the decision.

My goal wasn't just agreement, but ensuring everyone understood the 'why' and felt confident in the decision.









