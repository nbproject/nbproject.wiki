#Intro
**Q: What is NB ?** A: NB is an **in-place** forum web application: It lets you have discussions on top of documents. 

# For instructors
## Setup
**Q: I've never used NB before. How do I create a new class ?** A:  It's very simple:  Just fill in [this form](http://nb.mit.edu/newsite). [TODO: put a link to the tutorial]

**Q: I've used NB in the past. How do I create a new class ? A: Once you're logged in, click on you name on the top-right of the screen, and select the menu "Create a new class". 

## Managing Classes and Files. 
**Q: How do I delete a file from the class list? ** A: Once you're logged in, right-click on that file's name and select "Delete". 


# For Users 
##Login
**Q: How do I change my password ?** Once you're logged in, 

If there is a way to reset my password, I am unable to find it
A: You can ask for a password reminder near the login box, or use a direct URL, which doesn't require you to login.

***
Q: Nothing shows up on the main screen and none of the links work

A: Are you using Firefox? Currently NB requires Firefox (although we're hoping of supporting Chrome and Safari soon). If you need help, I'm happy to meet and help figure out what the problem is.

***
Q: I'm in the Approximations class and I'm not able to fill out the first poll. After clicking the link I got in the email, I clicked on details and saw the first poll. But it is simply an image and I can't fill anything out.

A: The PDF is rendered an in image indeed, but can create a note on top of it:

* To create your own note: Drag your mouse over the part of the PDF you want to comment on. An editor will appear, where you can enter your comment.

* To reply to an existing note: Right-click on the text of that note, and choose "Reply" from the context menu.

***
Q: Save viewing preferences (for example, which classes are selected). I'm not taking 6.042 any more, so I don't care about the 20 different chapters that show up and push my 6.006 documents (which I do care about) down to the bottom where I have to scroll or re-select classes to find them.

A: This is true. That's why we added specific URLs for each class. For instance, for 6.006, it's http://nb.csail.mit.edu/?id_ensemble=762 (you can also click on the name of the class you're interested in, from your "at a glance" view in NB to take you to that page.

***
Q: On Athena Firefox, if you delete a comment, it leaves a ghost comment which is un-deletable! 

A: Good point (don't worry though: NB considers it deleted, so that the next time you visit the page, it won't be there). I'm adding this to the bug list.
***
Q: how do I log in....I never even created an account...just received a link invitation to the 6.006 section? I can't even try to change/view my own password...

A: To login, go to http://nb.csail.mit.edu, which has a login menu (with an option to retrieve your password if you don't know it). Also, once you're logged in, you can change your password by going to the 'Settings' menu. You don't need to 'create' an account to use NB: you just have to accept an invitation that the faculty sent you.
***
Q: I like being able to go to a page where i can see replies related to my comments, however there is no way (that i can find) to get back to the files once i go there.

A: In firefox, you can Control-click in order to open a link in a different tab. This way, once you're done with viewing the replied related to your comments, for instance, you can go back to your NB homepage by just closing that tab. On a side note, once you're in the "collage View" of all the replies related to your comments, you can click on the filename to the 'PDF-reader-like', centered right on the region that you annotated
***

Q: I like that you can undo an 'i agree' but I'd also like to undo a 'reply requested'

A: In the current UI, users should be able to: If you click again on the "reply requested" option, it should undo it (the display may not refresh properly sometimes for reasons that I need to investigate, but in the meantime, going to the next page and back to the current page again should refresh enough of the display... sorry about that).
***

Q: Have you set up a wiki for discussing the tool? I was looking for a FAQ about the size of the pdfs NB handles, but I couldn't find a FAQ much less an answer to that question. 

A: Are there limits on size? We don't have a wiki yet, but you're right, we should definitely have one ! Regarding the limit on the PDF size, there's not a limit per se, but the current UI becomes less responsive for PDF that are more than 20 pages or so. This has to do with the fact that NB tries to fetch all annotations and images at one time, instead of fetching only what's needed. We've had faculty uploading document that were over 100 pages, but given the current UI, it's not recommended (especially since the server is currently on MIT campus, not at Kahn Academy, so you can't get 'intranet' speed.)

***
Q: I can't seem to select text in my pdf of a large Hebrew document. The document url is  http://nb.csail.mit.edu/?id_source=500 

A: This also a due to the fact that what you see online is just an image of your PDF (that will soon have hyperlinks and maybe words selectable later).
***

Q: I have a bunch of students commenting, but it isn't clear what they are commenting on. I see how scrolling over most of the comments highlights the section of the text, but on some I can't see. Is it possible to make the highlighting color darker? 

A: Sure, I can try to see if it's okay to use a brighter color.
***

Q: It would be really awesome if I could search all the readings for a keyword. So that if something related back to a topic covered earlier in the class I don't have to go sifting through all the previous readings, but could just search for that topic, and pull up a listing of all the places that word occurred in the readings.

A: Full-text search should be released very soon (at least for the text of the annotations and hopefully a bit later for the full text of the PDF as well) !
***

A: Participants can't be deleted w/ the current user interface. If you ever need to delete a participant, you can send me an email, and give me the email of that participant. Please note that this participant will lose all his/her annotations.

A: To see a list of participants, click on the "View details" link (right below "Invite Users"): You'll see - a list of files that have been uploaded on that group - a list of user for that group if you click the tab on the bottom.

***
Q: I can't figure out how to delete some files that I've added. Is that possible? Thanks for your help!

A: Sorry for the inconvenience, but it's not possible w/ the current interface, but we're adding this feature hopefully in our next release. Use it w/ caution, though, since it also "deletes" annotations from students for those files. In the meantime, let me know which files you need to delete, and I'll take care of it,
***
Q: You store passwords in clear text? Seriously, wtf?

A: Yes, currently we do: NB is a research platform that we've developed in order to study how students and faculty can benefit from each other's notes on the material, in an academic context... i.e. in a context where there's an honor code which implies that people won't be sniffing each other passwords or trying to game the system. I'm sorry for the disappointment if you thought it was more safe :-(

***




