---
title: Handbook Home
type: docs
---

#  R&D Handbook
## Web site: http://olympus.pages.olympus-ossa.com/handbook/

## Another tool for documentation?!
We already have many tools to document: Wiki, Knowledge base, Sharepoint, Teams, OneDrive, OneNote, shared folders... We don't tend to use them because they all have their weaknesses: some are not up to date so they cannot be trusted, and some are incomplete or inaccessible because they cannot be accessed by everyone and they are found in many different places. With a Handbook that generates a static website with Merge Requests, we can address the traditional tools weeknesses. 
But for this to work we must be disciplined, be transparent and use the Handbook-first aproach.

## But... We already have a Wiki!
The way Wikis work doesn't lend themselves to handbooks for several reasons, which GitLab have outlined on the [Handbook Usage](https://about.gitlab.com/handbook/handbook-usage/#wiki-handbooks-dont-scale) page.

In wikis it is impossible to make proposals that touch multiple parts of a page and/or multiple pages. Therefore it is hard to reorganize the handbook. Because GitLab Merge Requests and GitLab Pages are based on distributed version control you can split the role of submitter and approver. This allows for a division of work that keeps the handbook up to date:

Anyone who can read the handbook can make a proposal
Leaders (who tend to be short on time) only have to approve such a proposal

## Why handbook first
Documenting in the handbook before taking an action may require more time initially because you have to think about where to make the change, integrate it with the existing content, and then possibly add to or refactor the handbook to have a proper foundation. But, it saves time in the long run, and this communication is essential to our ability to continue scaling and adapting our organization.

This process is not unlike writing tests for your software. Only communicate a (proposed) change via a change to the handbook; don't use a presentation, email, chat message, or another medium to communicate the components of the change. These other forms of communication might be more convenient for the presenter, but they make it harder for the audience to understand the context and the implications for other potentially affected processes.

Having a "handbook first" mentality ensures there is no duplication; the handbook is always up to date, and others are better able to contribute.

## Why does handbook-first documentation matter?
A handbook-first organization is home to team members who benefit from having a single source of truth to lean on. This type of organization is able to operate with almost supernatural efficiency. An organization that does not put concerted effort into structured documentation has no choice but to watch its team members ask and re-ask for the same bits of data in perpetuity, creating a torturous loop of interruptions, meetings, and suboptimal knowledge transfers.

## Single Source of Truth
By having most company communications and work artifacts be available to everyone, we have one single source of truth for all GitLab team members, users, customers, and other community members. We don‘t need separate artifacts with different permissions for different people (which is the case with Teams or Sharepoint). So when we start using and contributing to the handbook, we stop refering and contributing to our other sources (Wiki, Sharepoint, OneDrive...)

## Transparency
Be open about as many things as possible. By making information public, we can reduce the threshold to contribution and make collaboration easier. 

## The suggested workflow comes from GitLab Flow and follows these steps:
1. Individual identifies content that needs to be added or changed
2. Individual creates an issue in the project with the change they intend to make
3. Individual clicks the Create Merge Request button from the issue (it automatically creates a branch)
4. Individual opens the Merge Request, clicks on Web IDE or checkout code if familiar with git
5. Individual creates new pages or updates existing pages
6. Individual resolves "Mark as ready" in Merge Request and assigns to a maintainer
7. Maintainer reviews change in Merge Request screen using the Changes tab
8. Maintainer provides feedback on the specific code (comment on a line or section)
9. Individual updates the page as directed or discusses further
10. Maintainer merges the change

References:  
https://about.gitlab.com/company/culture/all-remote/handbook-first-documentation/   
https://about.gitlab.com/handbook/style-guide/  

