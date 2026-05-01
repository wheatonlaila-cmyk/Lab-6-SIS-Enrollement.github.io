# Lab-6-SIS-Enrollement.github.io
In a student information system (SIS) dashboard, what are 3 descriptive analytics KPIs you would show for one term, and what does each KPI tell you

Your Answer:
Managing a student information system for a single term is all about catching the vitals of the campus in real time so we can stay ahead of any issues. First, the term to date retention rate is a massive priority because it tracks immediate persistence. It shows us exactly how many students are sticking it out after the add/drop period, which helps us spot melt and step in if external stressors are hitting the community. Next, we need to look at the average credit hour load to understand our academic velocity. It tells us if the student body is leaning more toward part time or full time status, which is key for forecasting graduation timelines and making sure everyone is on a path that matches their goals. Finally, tracking the course completion rate, specifically focusing on W grades, acts as a serious performance health check. It helps us identify bottleneck courses that might be causing students to struggle, allowing us to redirect tutoring resources or support to exactly where they are needed most before the term ends.

 
Question 2
1 / 1 pts
Using SIS enrollment data, how do you calculate and interpret the drop rate for a course in a term? What would a high drop rate suggest?

Your Answer:
To calculate the drop rate, you take the total number of students who withdrew from a specific course and divide it by the total number of students who were officially enrolled after the add drop period. Then multiply that result by one hundred to get the percentage. Interpreting this number is all about identifying where students are hitting a wall. While a small percentage of drops is expected, a high drop rate is a major red flag that usually suggests the course has become a bottleneck. It often means the curriculum is disconnected from the students' prior knowledge or that the workload is perceived as unmanageable. It can also indicate that academic advising might be placing students in the course before they are truly prepared for the rigor. Essentially, a high rate tells us there is a gap between student expectations and the reality of the classroom that we need to bridge with better support or a review of the course structure.

 
Question 3
1 / 1 pts
In the SIS BI context, explain the difference between transactional (OLTP) tables and a data-warehouse summary table. Why is the summary table better for descriptive reporting and OLAP “slice & dice”?

Your Answer:
Transactional tables would be built for the day to day grind, focusing on processing individual tasks like a student registering for a class or a grade being entered. They use a normalized structure, which keeps data clean but makes reporting slow because you have to join a bunch of different tables together just to see a full picture.

Summary tables in a data warehouse are built specifically for analysis. They take all that scattered info and pre combine it into a single, wide table. This is way better for descriptive reporting and slicing and dicing data because the system doesn't have to work as hard to find answers. Instead of digging through multiple sources, you have a consolidated view that lets you quickly filter by things like major or term to see exactly what’s happening on campus.
