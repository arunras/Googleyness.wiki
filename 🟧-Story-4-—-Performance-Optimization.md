***
**Story 4 — Performance Optimization:** SQL, Backend Scaling 
***
👉 Best for: **impact, problem solving, production, prioritization**

⚠️ **SITUATION:**  
We started seeing performance issues in a backend service where certain APIs had high latency under load. This was impacting user experience and increasing system load.

🎯 **TASK:**  
My responsibility was to identify the root cause and improve performance without introducing risk to production stability.

🚀 **ACTION:**  
I took a data-driven approach:
* Analyzed logs and metrics to identify **slow database queries**
* Found that queries were retrieving **more data than needed** and missing proper indexing
* Optimized queries by:
  * Reducing unnecessary joints
  * Selecting only required fields
  * Adding appropriate indexes
* Introduced **caching** for frequently accessed data
* Validated improvements using performance testing before full rollout

I also ensured changes were incremental and safe to avoid production risk.

🏆 **RESULT:**  
* Reduced API latency significantly 
* Lowered database load
* Improved overall system responsiveness

Moree importantly, we improved our approach to performance by adding better monitoring and query review practices.

***

🎯 **User this story for:**  
> * Performance / scaling
> * Production issues
> * Data-driven decisions
> * Prioritization
> * Biggest impact
