This is the current roadmap for MuckRock's development, in rough order or development priority. As issues are given milestones, individual components will be removed from below the headings and linked to from this page.

Task Automation
=============
* Focus on how effective machine learning can be at classifying tasks
* Spam filtering on orphans?

Prototype
=======
* Get task system integrated with app and used by staff.

Basic Request Collaboration
======================
* Allow letting specific users view shared embargoed requests
* Allow letting specific users take action on shared embargoed requests (two level of sharing: view and edit)
* Way to invite unregistered users to join site (simple email that says ~ Joe would like to share a request with you. Register here, and then let them know when you're ready)

Estimated Completion Date Handling
============================
* Add estimated completion date field.
* Only follow up every six months unless past estimated completion date.
* Allow user to set estimated completion date.
* Include estimated completion date in follow up email.

More Tasks
=========
* Reviewing multi request
* Reviewing changed request status
* Reviewing autoimport
* Unanswered requests

Shorter Follow Ups
===============
* Reduce communications included in follow ups: Only original communication plus up to five other communications, including most recent communication, and the prior four communications but not including previous auto follow up messages.

Improve upgrade flow
================
* Include embargo button for non-pro users, prompting them to upgrade
* Make special offer for community users wanting to embargo costing just $20 for first month.

Improve upgrade flow
================
* Include embargo button for non-pro users, prompting them to upgrade
* Make special offer for community users wanting to embargo costing just $20 for first month.

Question and Answer Improvements
==========
* Include questions in sitemap.
* Allow users to delete their own questions.
* Allow admins to delete questions from front end.
* Allow answers to be posted from same page as question, rather than sending user to new page.
* Allow private questions?


Crowdfunding Enhancements
======================
* Crowdfunding on projects

Generic Tasks
===========
* Allow creation and assignment of generic tasks
* Include tasks that are already completed
* Allow users to email in tasks
    - to task+secretkey@tasks.muckrock.com
    - to task+secretkey+tuesday@tasks.muckrock.com will snooze task until tuesday

Support Users
===========
* Allow purchase of requests for users.
* Show user crowdfunding page
* Enhanced user profile.

Integrate search + filtering
====================
* Add full-text search of OCRd material via DocCloud
* More advanced search (by filetype?)
* The search and filtering systems should be the same.

Request Mix Ins
============
* Allow suggested language for inclusion/replace default language on a per agency basis.
* Allow suggested language for inclusion/replace default language on a per jurisdiction basis.
* Allow suggested language for inclusion/replace default language on a per user basis (reporter can save certain mix ins).
* Mix in system helps craft appropriate appeals

Agency Kudos and Notes
===================
* When an agency completes a request, allow a user to either send a quick thank you note, and add one to a counter for that agency's karma (or some other positive measure)
* Or B, if they aren't happy, leave advice for other requesters, like a Foursquare Tip. The goal is to get them to send positive reinforcement for good agencies, and do something positive (advice) even when agencies are not helpful.

Improved Picture Upload + Metadata
============================
* URL for source
* Metadata on type: Photo, Flag, Seal, etc.
* Submitted by username

Files of Unusual Size
================
* Web based way to upload files
	- https://github.com/konklone/bit.voyage#working-demo
* Handled of files up to 100GB

Store
====
* Allow selling of schwa
* Integrate with crowdfunding so backers can get rewards.


User uploads of files
===============
* Figure out consistent way to include PDFs (and possible other file types including txt, doc, docx, etc) in outgoing communications such as fax, email, and mail.
* Do sanity checks so we don't send over 100 page faxes if something is uploaded in this system. Cap at 6 pages?
* Allow users to attach PDFs (and possible other file types) to requests, with clear indication that this is for supplementary material only

Appeals and Complicated Requests
===========================
* Way to break out appeals from normal request flow as a "sub request"
* Way to break out complicated requests (such as referrals) into a sub-request.

Improved Email Notifications
======================
* Monthly summary emails.
* Daily Task Summary Emails
* Built-in Stat Emails
* Appeal Reminders
* Rich HTML + Plaintext
* Summary emails to agencies letting them know what's open in liu of mass emails.

Built-in Dashboard
==============
* Lives right on site.
* Still not sold on this.

Allow non-admins to use task system
============================
* System so that tasks must be verified by multiple people for accuracy
* Embargoed requests do not go through public system
* Generate assignments integrated into task system, including:
	— Twitter handles for agency
	— Verifying twitter handles for agency
	— Pictures for agency
	— Classifying pictures of agency (seal? flag? picture of office?)

Enhanced Multi-Request
===================
* File by type of agency
* Save and share common request groups (largest 50 police departments)
* File with agency by type + location, even if we don't have it (PDs in 30 states)
	- Generates appropriate tasks to add those agencies.

Enhanced Writing Interface
=====================
* Start with a great interface for public notes.
* Consider integration with WP-admin API to take advantage of great WordPress writing tools.
* Think deeply about what kinds of content we need to facilitate: Closely coordinate thinking of this with progress on Whitewash.

On-site Marketing Tools
==================
* Bring back utility of sidebars for promoting crowdfunding campaigns, news content, etc.
* Create areas on home page to promote news content.

Search & Filtering
==================
* Merge search and filter interfaces
* Have search rank more intelligently
* Have search cover users, agencies, jurisdiction.

Twitter & Site archiving
==================
* Archive and store tweets of gov agencies, officials using politiwhoops
* Archive and store changes in web pages of government and official web pages.
* Allow alerts to be set up and data export
* Figure out pro user benefits? Deleted tweets? Access over more than x months old?

Suggest similar requests
========================
* Way to reduce duplicate requests

Mechanical Turk integration
=====================
* Work to get un-automatable tasks outsourceable to Mechanical Turk. Only non-embargoed tasks.
* Make it flexible so other types of tasks down the road also can be Turkable (the news heroku of Mechanical Turk)

Encryption
========
* Allow users to upload public key.
* Allow users to get email notifications encrypted.
* Via plugin, allow client-side encryption of notes (similar to pgp.js/using PGP.js)
* Allow encryption of tasks

Get Off Google Analytics
===================
* Move to self-hosted Piwik

Request Page Refresh
=================

Profile Page Refresh
================

Agency Page Refresh
================

Jurisdiction Page Refresh
===================

Homepage Refresh
===============


Request Tracking
=============
* Allow users to track requests not filed through MuckRock on MuckRock.
* Fee after 10 requests to unlock "unlimited" request tracking.


Caching Experiments & Site Speedup
=============================

Staff Icons
===========
* Something to distinguish staff from non-staff
* On Q&A, request pages, profile pages, etc.
