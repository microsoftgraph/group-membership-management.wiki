## **Why use the Group Membership Management (GMM) tool?**
Organizations routinely use groups with large number of members for executive communications, company townhalls and other collaboration scenarios. Keeping the membership rosters of such groups current is critical to ensure the right audience is included. 
Stale rosters have consequences - imagine how a team that was recently moved into an organization feels when they are excluded from their VP’s townhall because the townhall community member roster was not updated? 

Group owners spend countless hours, manually reconciling with spreadsheets or existing security groups to keeping the group membership accurate. It is much more efficient to have individuals maintain sub-group memberships (with <50 members) and automatically assemble the parent group roster as an aggregation of sub-groups. 

We want to share with you a tool that we have developed and used at Microsoft which makes it easy to manage a large group roster by taking advantage of existing security groups and/or smaller groups kept up to date by teams within the larger org.

## **Introducing the GMM tool**
This is a .NET service that generates a parent group membership roster by regularly synchronizing it with memberships from specified Security or Microsoft 365 groups. Deploying the tool requires experience in building, deploying, and managing Azure services. Group owners can then work with the admins to help manage the membership of their groups. 

## **Pre-Requisites**
* Azure subscription - The tool is based on .Net, Azure Functions and Azure Table Storage. All of these are requirements and must be deployed onto the Azure subscription.
* PowerShell v5.1 or later
* Access to Azure DevOps Repository and Pipelines
* Visual Studio Community, Professional or Enterprise Edition(s) or Visual Studio Code
**## Tool capabilities**
* Provide as input: 
* > Source group(s). These can be nested several levels deep.
* > Destination group (Microsoft 365 Group or AAD-mastered Security Group)
* > Frequency of sync (as set by the Tenant admin)
* Outcome:
* > Flat list membership of the destination group kept in sync with the aggregated membership from source groups Note: Membership changes to the destination group outside of the tool are overwritten by the tool. Membership changes need to be made to the source groups for them to persist.     
 
## User scenario where GMM tool can help
1. Corporate communications manager Megan wants to setup a Microsoft Teams team for their North America sales leader Adele.
1. Membership of the team should include all Sales employees in US and Canada, and the Global Sales Support teams. 
1. Aggregate membership would be over 700 members and Megan does not want to manually manage the membership of the team and risk it not being accurate or current.
1. Megan wants to leverage existing security groups (or could be distributed groups) that already have the membership she needs. These security groups are “SalesUSSG”, “SalesCanadaSG” and “GlobalSalesSupportSG”. 
1. Megan creates a team called “North America Sales Comms” in Microsoft Teams.
1. Megan works with her company’s IT admin to set up the GMM sync for this group with the following criteria:
1. > Source groups: “SalesUSSG”, “SalesCanadaSG” and “GlobalSalesSupportSG”
1. > Destination group: “North America Sales Comms”
1. IT admin kicks off the onboarding sync for “North America Sales Comms” group and GMM generates the membership list based on the source groups’ memberships at the time of execution.
1. From then on, GMM periodically runs at specified intervals, set by the admin, to keep the membership current with the membership changes on the source groups.

## Architecture

[Link to architecture diagram](https://github.com/microsoftgraph/group-membership-management/blob/master/Documentation/Architectural%20Diagram%20-%20External.pdf)

![GMM Architecture](https://github.com/microsoftgraph/group-membership-management/blob/master/Documentation/EArch-external.jpg)


## What is the support for this tool?
At Microsoft, the tool is extensively used by department chiefs of staff for the typical use cases mentioned above. The groups are anywhere between few hundred to tens of thousands of members pulling in from multiple security groups nested several levels deep.

The tool is being shared as an open-source project in the hopes of helping with similar opportunities in your organization. **The solution is provided “as-is” and Microsoft is not providing additional support**. Code contributions are not being accepted at this point, but there are plans to allow code contributions in the near future. The GMM Support team will be watching the forum and answering any questions you may have with the installation/set up or use of the tool. Do let us know your feedback. What are the scenarios the tool helped you with? What improvements would you like to see? Looking forward to hearing from you! 

## FAQ
Q: How will the destination group roster show in the group?
A: The membership on the destination Microsoft 365 Group shows a flat list of members pulled in from all the source groups.
Q: Can I use security groups and DLs/DGs as source groups
A: Yes, as long as they are mastered or synced to AAD, they can be used as source groups

Q: Does the GMM tool account for restrictions around Group policies and IB Policies?
A: No, GMM tool does not have any logic to implement restrictions around Group policies or IB policies. Admins can check if IB policy is enabled using cmdlet Get-InformationBarrierPolicy.

Q: Will the tool work with on-premise security groups as source groups?
A: Yes, if the on-premise security groups are synced to AAD, they can be used as source groups in GMM. 

Q: Will the tool work with on-premise security groups as destination groups?
A: Yes, as long as the security groups are mastered in AAD. If not, they cannot be used as the destination group. This is because, the tool requires GMM App ID to be added as owner of the destination group in AAD. Since the owner of an on-premise security group is not synced to AAD it cannot be used as a destination group.

Q: Would a member know that the group they were added to is being managed by GMM?
A: There is no indication to the end user that a group’s membership is being managed by GMM. A member added to the group may be confused as to why they were added to a group they did not join. The group owner would need to manage the communication around this.

Q: For a GMM-managed group, is the membership locked in the application end points? Ex. if a member is added or removed from the Microsoft 365 Group, from say, Outlook, Teams, Yammer, Azure portal etc., will these changes be overwritten the next time the GMM sync job runs?
A: Members may leave the group in the applications like Teams, SharePoint etc. However, they will be added back to the group the next time GMM sync runs. Only membership changes made to the source security groups will persist in the destination group. 

Q: Does the GMM tool also manage the owners of a group or is it only the members? 
A: GMM only maintains the members of the group and not owners. It is up to the Group Owner to manage the owners in their groups.

Q: What reporting is available?
A: There are no reports that track what members are added or removed to ensure privacy. The quantity of changes are logged in Log Analytics. AppInsights is used to track exceptions and server usage information.
Q: Is there a demo of the tool?
A: Link to Sep 2020 Ignite demo.
 
