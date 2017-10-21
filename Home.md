Welcome to the Lewischen wiki!

# Selected Feature List
1. Support two types of users: administrator and developer
- 2.User registration
- 3.User log in and off
- 4.Group similar forum questions using machine learning algorithms (e.g., clustering). You should store the following details for each cluster:a.Titleb.Related forum posts.
- 5.Store issue details. Each issue detail is a summary of multiple similar original forum questions (generated from the clustering). You should store the following information for each issue:a.Summary of the issue (external text summarisation algorithms might be required)b.Number of related postsc.Number of users (total across all posts)d.Cause of issue (context). Note that each related question may have a different context, so you should also use clustering techniques on the context to group these within each problem cluster. For each context, show its summary and the number of users reporting this context.e.Assignee(s).f.Current status. 
- 6.Sort issues. Sort categories by priority (based on the number of forum posts related to the issue). 
- 7.An administrator can add a forum post to a cluster.
- 8.An administrator can remove forum post from a cluster.
- 9.An administrator can delete a cluster – all related forum posts should be put into single question clusters. 
- 10.An administrator can assign an issue to a developer.
- 11.An administrator can unassign a developer from an issue
- 12.A developer can mark an issue as resolved
- 13.Data should be stored in database