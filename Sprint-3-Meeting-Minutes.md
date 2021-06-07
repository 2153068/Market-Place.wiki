# Sprint Planning

_13 May 2021_

**Members present:**

* Shlomo Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Vusumzi Booi
* Sisonke Msezane
* Sithole Tawanda
* Moshe Brill
* Rylan Perumal (lecturer)

**Members missing:**

* None

So far so good

Add the username of whoever is logged in next to the user icon and make the user button clickable and add a logout button to there (instead of where it is currently) OR we can keep the logout button to where it is currently.

Next, we want to add a add to cart page

We want to display it in some sort of list structure where each list item contains a small version of the picture, the price and the quantity and with the quantity you want the user to be able to add/minus quantity of the stock and a remove button from the cart.

We want these changes on the cart to be reflected on the database, like a temporary database and only if the user confirms the order do we make changes to database, so this should be a temporary place to store any potential changes to the database and we want it so that if the user logouts when they login again another time the items on their cart will still be there and they continue their purchasing.

All the products on the database and website are currently just “Product 1, Product 2 etc.” we need to label all this data and give things proper names (This isn’t a user story, and it’s useful to do)

Another suggestion that Rylan has for our testing to set the amount of stock of each item to be really high, as well as the user’s credits to be really high so we don’t have to worry about those things while testing for the time being.

After the cart page the user needs to proceed to the checkout page where the user can input all their important purchase details (Rylan specifically focused on the delivery address when talking about it in the meeting) and after that be able to complete the order and we will mark it off on our database that the items were purchased and will go to a specified address. 

Cart features (User stories):
* Ability to add an item to the cart
* As a user view the items, I’ve added to my cart
* Increment/Decrement amount of product selected 
* Remove items from the cart

After that we can think about how we want to capture the user’s delivery details. Rylan describes a system where like we can remember the last 3 addresses a user uses, but states this can be a down the line later user story that doesn’t need to be implemented yet.

Our main priority would be to allow the user to enter a delivery address and after that stage the user needs to be able to purchase the products.

We want an order history table (what items the user has bought; what items has been bought on our site in general)

Want to use a credit/money check system (To check if they’re able to afford a purchase)

For the time being we’ll just assume users have infinite number, but we should so long code things with checks for if the user has enough money or not to make things easier later down the line.

Check whether or not a user can buy an item or not (And after every purchase decrement the amount of money the user has)

So, with the address thing for this Sprint, we have 5 user stories for this sprint, and the purchase thing is an optional extra (Backlog) that we can work on if we finish the 5 user stories for this Sprint and have time left, we can do the purchase things next (We need to do it eventually though, it’s just not required for this Sprint)

For now, don’t worry about user’s money/credits, later down the line we’ll figure out a better process of handling it. (We aren’t going to do a payment plugin right now, but maybe later on in 2nd Semester)

If the user doesn’t have enough money, we want to send them a warning message (But only when they choose to pay)

## Sprint Planning part 2
_14 May 2021_

**Members present:**

* Shlomo Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Vusumzi Booi
* Sisonke Msezane
* Sithole Tawanda
* Moshe Brill

**Members missing:**

* None

We started the meeting by checking up on some things from Sprint 2 that weren’t quite done when we last met and just made sure everything is correct and updated

Willian will help Tawanda with the Software Architecture starting today

Shlomo will talk to the tutor to try and clear up some confusions in regards to the difference between the sprint review and sprint retrospective.

Roles:
* Proof of Scrum Meetings: Shan
* Requirements Analysis Document: Moshe + William
* Software Architecture and Design: Tawanda + William + Sisonke
* Software Sprint: Yaakov + Moshe + (Possibly) Tawanda + (Possibly) Sisonke + (Possibly) William
* Continuous Integration: Shlomo + Shan
* Test Driven Development: Shlomo + Shan
* Project Polish: Everyone

Two main things to update from the wiki

Add to cart + Checkout wiki page

# Backlog Refinement

_14 May 2021_

**Members present:**

* Shlomo Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Vusumzi Booi
* Sisonke Msezane
* Sithole Tawanda
* Moshe Brill

**Members missing:**

* None

Going into Sprint 3 we added a few items to our backlog, specifically an Order History page, Purchase verification and a clickable user button.

The Purchase verification specifically refers to implementing a credit system that allows users to buy credits and use those credits to buy items and if they don't have enough credits they won't be allowed to proceed to checkout.

We also moved some of the backlog from Sprint 2 to be User Stories in Sprint 3 specifically The Add to cart button and add to cart page.

# Sprint Retrospective with Tutor

_24 May 2021_

**Members present:**

* Shlomo Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Vusumzi Booi
* Sisonke Msezane
* Sithole Tawanda
* Moshe Brill
* Ahmad Soni (Tutor)

**Members missing:**

* None

We’re starting the meeting off by going through our sprint meetings then we’re going through the user stories + backlog.

The meetings + user stories + backlog looked good, Soni didn’t have any problems with it.

We needed 7 diagrams for software architecture. 6 of the 7 were on the GitHub, and the Architecture Diagram was wrong. Tawanda did all of these
Sisonke did an Activity Diagram and Sequence Diagram that Soni said both were good.

Soni tells us to remove the Architecture diagram and upload the proper 7 diagrams (The two from Sisonke) and to polish the diagrams (Like fixing spelling errors).

The software architecture section is otherwise fine.

Next we showed Soni our website so that he can compare the user stories and what we actually did to see if we did all User Stories. Soni has a problem with the “Display Username” user story because it’s a bit “thin” to do, but if Rylan gave it to us it’s probably fine.

Next was the testing development and this part needs a lot of work, we need to write tests for each user story and currently the members working on it have no idea how to proceed forward. We need to have the tests done before Sprint 4 (Our last Sprint).

Main things to work on for final release:
* Get our testing done.
* Everything we’ve learned up until now needs to be applied for all 4 Sprints
* Update our Software Architecture Diagrams for the last Sprint
* Code Coverage needs to be 80%+ for full marks

***

## Sprint Retrospective

_28 May 2021_

**Members present:**

* Shlomo Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Vusumzi Booi
* Sisonke Msezane
* Sithole Tawanda
* Moshe Brill

**Members missing:**

* None

William: Said he was late for lots of meetings and had some internet issues and wants to fix that. He wants to try and fix that going forward in this Sprint. Willian doesn’t like how we’re going about the coding currently and feels like we aren’t communicating things well enough and he can’t properly work under these conditions. He wants to change how we handle the software sprint going forward so work can be properly distributed among the coders for that Sprint.

Yaakov and William had a back and forth about how to fix the coding part of this specifically, and set up a plan for how they want to deal with Sprint 4 to fix the coding problem and have communication be better.

We set up a new even busier meeting schedule for Sprint 4 so we meet up more often and make sure EVERYTHING gets done before the sprint ends.

# Sprint Review

_27 May 2021_

**Members present:**

* Shlomo Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Vusumzi Booi
* Sisonke Msezane
* Sithole Tawanda
* Moshe Brill
* Rylan Perumal (lecturer)

**Members missing:**

* None

We started the meeting off by showing Rylan what we’ve worked on so far and finished in Sprint 3 as well as some parts of the backlog we started working towards but didn’t finish yet.

We then showed Rylan our Tai.ga page and what we’ve done on there.

Rylan seemed to like what we’ve done so far and had no massive qualms, he also asked where we were hosting our webpage and when we said it’s on firebase he was happy with that.

Rylan asked us about our incomplete checkout button and what it does currently, and currently it doesn’t work perfectly, it doesn’t 100% remember the items from the cart and it doesn’t check the prices properly, but Rylan is okay with it not working yet since it wasn’t for this Sprint.

Overall Rylan seemed quite happy with our Product so far.

# Daily Scrum

_16 May 2021_

**Members present:**

* Shlomo Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Vusumzi Booi
* Sisonke Msezane
* Sithole Tawanda
* Moshe Brill


**Members missing:**

* Vusumzi Booi

Discussed how things are going

Shlomo first said that Shan + Shlomo will probably only finish the testing by Thursday

Tawanda managed to set up the code on visual so he can start working on the software sprint

Tawanda doesn’t know what to do for the software architecture and will ask Rylan

We briefly discussed what other people in the group have done, asked if anyone needs help etc.

We also scheduled another meeting for Next week Thursday at 11pm

Shlomo + Sisonke will be setting up GitHub + Visual studio tonight at 10pm

***

_20 May 2021_

**Members present:**

* Shlomo Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Sithole Tawanda
* Moshe Brill


**Members missing:**

* Vusumzi Booi
* Sisonke Msezane

From Shlomo + Shan: The github build from the previous sprint is running, we have some confusion on the TDD but will work it out and get it done before the Sprint ends

From Tawanda: He has been working on the Software Architecture and asked the other two assigned to it (William + Sisonke) haven’t been assigned work yet, he is unsure if the diagrams are correct or not and plans to assign the work to both of them later. 

From Yaakov + Moshe: They’ve been working on the sprint code and should hopefully be done with it soon. The others assigned to it are yet to help with the coding but it is secondary to their focus in the product.

***

_23 May 2021_

**Members present:**

* Shlomo Brill
* Shan O’Neil (minutes writer)
* Yaakov Brill
* Moshe Brill


**Members missing:**

* Sithole Tawanda
* Vusumzi Booi
* Sisonke Msezane

Meeting cancelled due to not enough members showing up.
Shan and Shlomo met afterwards to discuss code coverage and how to create proper test cases.