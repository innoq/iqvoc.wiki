# The Editorial Team & the Rest of the World

Initially iQvoc comes with one predefined administrator with Email admin@iqvoc and password admin.

If you are the administrator the first thing to do is to modify your profile and change the password.

1. Klick on "login" on the right hand of the menu bar.
1. Type Email admin@iqvoc and password admin, klick "login"
1. The dashboard appears - we come to this later.
1. Select administration > users from the menu bar.
1. Find yourself in the users list. Initially, there will be only you. Klick "edit" on the right.
1. Edit your profile and password, click "save".

If you are the only member of your editiorial team, you're done.

Large thesauri are usually maintained by a distributed team of domain experts and linguists. iQvoc supports different user roles with different rights for this scenario:

* anonymous (not logged in) = see all published concepts and collections (XL: XL-labels as well)
* reader + see the work in progress an leave comments
* editor + create and modify concepts and collections (XL: XL-labels as well), but not publish them
* publisher + publish or reject changes
* administrator + create & modify users, export and import, configuration.

To see how this works together you should create one reader, editor and publisher at least.

Click to "new user" in the user administration.

Edit the profile for each user and make sure to select the intended role and click "active" before you save.

For simplicity we created the following users in this tutorial:

* Robert Reader (reader), reader@example.org
* Emma Editor (editor), editor@example.org
* Pete Publisher (publisher), publisher@example.org


# Creating a Concept

Log in as Emma (editor@example.org). 
In the dashboard select "new concept" on the right.
The dialog is rather self understanding, some notes:

* Reminder: give a date in the future and this concept will be listed in the dashboard even after it has been published.
* Expired at: once a concept has been published it cannot been deleted, as it may be referenced somewhere in the open world. Set an expiration date instead ("best before").
* Labels: the must be not more than one preferred label in each supported language. (XL: select XL-Labels instead of typing the literal form here).
* Definitions and various kind of notes: "Add" opens a set of two fields: one text field and a language selection. Add as many as you like.
* Relations and Matches - we come to this later.

Click on save so far.

In the following dialog you find version information and valid options. 
* "Publish" is disabled, as you are Emma the editorial now. 
* "Check Consistency" will try to detect logical mistakes (which is impossible in this state of work)
* "Start Editing" continue editing this concept version.

@robert - wo ist das entsperren?

Before we continue editing we examine the appearance of the new concept in the dashboard (click Dashboard in the menu bar).

@robert: Das Concept hat kein locked by


# Editing a Concept

Next thing to do is moving this concept to some place in the hierarchy. Looking at the current hierarchy of the Hobbies thesaurus, we cannot find a place, so we decide to create a new top concept "serious hobbies". Do so as before, but select Top Term in the Relations Group.

Now look at the hierarchy again. Select "Draft" on the right which will show you the work in progress.

The additional symbols of the draft mode are:
* cross - move this concept to a different place in the hierarchy. This only works if the concept is not locked by some editor, and it will leave the concept with the new parent in locked mode.
* lock - indicates the concept has been locked by some editor, you cannot move it.

@robert: hier erscheint das neue Concept als locked, im Dashboard nicht.

* magnifier: quick concept view pops up

Now you find "serious hobbies" as an unpublished (greyed) new top term.

@robert: hier sehe ich "editorial team" gar nicht, da kein parent und kein top term. Ich hätte "editorial team" aber gerne dort hin geschoben. Wir haben da schon mal Lösungen dikutiert, ich dachte an eine Art ClipBoard am Rand, in dem alle verwaisten Konzepte zu sehen sind.

What we don't see is the first concept we created in this session: editorial team. This is because it still has no parent and we did not make it a top concept. So it has no position in the hierarchy, some call it orphaned. 

Would be nice to see such orphaned concepts i a shoe box somewhere on the screen, so you can move concepts from the shoe box to the tree and vice versa. But this has not been implemented yet.

So we have to pick up the orphaned concept from the dashboard by clicking on its name in the concept list. 

In the concept dialog we click "start editing".

@robert: erst jetzt erscheint "Instance has been locked", das sollte schon nach dem ersten Speichern gelockt sein.

Go down to the Relations group and start typing "serious ..." in the Broader term field. "serious hobbies" will appear to be selected. 

The Relation group now shows a box for the selected Broader term. This box has a little x on the right to remove it. 

Click Save. The concept dialog will show a new option header.

Below the version info you have two new options:

@robert: warum nicht schon nach dem ersten save?

* send to review: will indicate to the publisher that you feel you have done.
* unlock: this will allow other editors to take over.

Now we go back to the hierarchy (Concepts in the menu bar) in draft mode, and we will find editorial team as a child node of serious hobbies.

# Options of the Reader

Logout and log in again as Robert (reader@example.org). You will arrive in the dashboard. It will pretty much look the same as for the editor, but the options on the right are grayed, you cannot create concepts or collections.

When you click on editorial team in the concept list, ...

@robert: warum keine permission?

Hierarchy:

@robert: warum kein draft?

Search:

@robert: warum kann er editorial team nicht finden?

Robert should be able to leave a comment, but this has not been implemented yet.

# Options of the Publisher

Logout and log in again as Pete (publisher@example.org).

In the dashboard ...

@robert: send to review nicht in der State Spalte aufgeführt.

In the concept dialog ...

@robert: kein publish?

# 