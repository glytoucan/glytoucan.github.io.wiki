# Glytoucan Project 2016

## Overview

This is a qwiki page to brainstorm the next and final year of this project.  While 2015 was quite eventful, with the paper being published and an RDF-only version 1 officially released.  There are still a few minor bugs, however these issues can be cleanly swept up by reviewing with a refreshed look at the entire [system](http://code.glytoucan.org/system/).  It would be good to also take a look at the project workflow, and see if there are better ways to collaborate/document/discuss.

### Project workflow

While it is true that a lot of work was accomplished, there is always room to improve.  Since this was a newly started project it is equivalent to founding a new organization with a variety of members.  Also, there didn't exist any previous software to compare to, so the first year was mainly focusing on the infrastructure and prototype (startup phase).

There was some effort made to have a working functionality requirements specification, however as we were still in a prototype phase, the architecture and system flows drastically changed over the project lifetime.  It can now be said that the current version is stable enough to begin managing as a more typical project management method.

As we've moved a lot of the code into github, having a more open-source project method would drastically increase our performance.  Therefore I'd like to propose the following as the general cyclical workflow for all of our system functionality:

1. Define and discuss the specification by writing it up in templated form: [example](http://code.glytoucan.org/system/images/).  [This](https://github.com/glytoucan/glytoucan.github.io) is the specification repository.
1. Based on above specification, write out any issues into the specification repository.  Please try to assign.
1. Put source code into github under the appropriate license and organization.
1. If possible, have it run under a build automation tool (jenkins or github plugin) to execute test cases when a push is made.  (optional)
1. When an issue/bug occurs, create an issue under the appropriate source code or specification repository.  Please try to assign or @mention anyone that should be involved.

Please contact me @aokinobu if there are any issues with this.

## Objective

As the final year of this project, it is important to note that focus should be put on properly documenting all functionality about the system.  It should be possible to the site to exist on it's own without interruption and automated maintenance.  There also should be a literal, specific goal in mind when defining an overall objective for the final year.  More emphasis should be put on distinct data such as number of users who have registered and other data points that can be tracked to see how the system will be used continuously.

## New Functionality

Now that the base system is stable, a lot of new functionality can now be safely added.  With the objective in mind, functionality should be focused on more convenience to users and better data management.

### Favorites

Within the profile page, it would be interesting to have a link that would contain a list of glycans that were of particular interest.  The structures in the list could be "starred", and after logging back into glytoucan, the list can be seen and structure viewed again.

This, similar to the hashkey data, is data that should be deleted when "unstarred".  Thus before this can be implemented, an efficient method to manage updating/auditing/deleting data should be considered.

### Auditing

Auditing is the tracking of data.  It is recording who changed what, when.  A complete log of data that is deleted, and why will be recorded.  This can be an independent server that can interact with RDF data directly.

### Web Services

As the new [system](http://code.glytoucan.org/system/) is moving back to the 3-tier architecture, all of the functionality interacting with the RDF should be moved to web services, and the [client](https://github.com/glytoucan/client) used to retrieve this data.

### Monosaccharides

The api from thomas should be complete soon.  How this is implemented should be clearly documented.