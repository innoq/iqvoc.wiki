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

Now you find "serious hobbies" as an unpublished (greyed) new top term.

The additional symbols of the draft mode are:
* cross - move this concept to a different place in the hierarchy
* lock - indicates the concept has been locked by some editor

@robert: hier erscheint das neue Concept als locked

* magnifier: quick concept view pops up

@robert: hier sehe ich "editorial team" gar nicht, da kein parent und kein top term. Ich hätte "editorial team" aber gerne dort hin geschoben. Wir haben da schon mal Lösungen dikutiert, ich dachte an eine Art ClipBoard am Rand, in dem alle verwaisten Konzepte zu sehen sind.





# Options of the Editor


# Options of the Publisher