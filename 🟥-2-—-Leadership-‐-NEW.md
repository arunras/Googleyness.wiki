# 2. Led Project without Authority?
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