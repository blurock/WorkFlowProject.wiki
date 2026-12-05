*** Goal
The goal of this is to plan how to publish this web interface to the web using Google Cloud Run and take into account:
1. Do I have to worry about GDBR requirements
2. User Allocations, in terms of time and in terms of firebase compute resources.

This is the initial set of questions and concerns, I want to go through several iterations before making decisions.
I also want to understand what the issues are (if I haven't mentioned them here). 

*** User Allocations

The main reason I mention the user allocations is this
1. The interface, at the moment is running on a free tier of firebase. 
2. It is used by a small number of users, currently just me. 
3. If a user starts using regulary or intensively, we will run out of the free tier and will have to pay for the service. 

*** Google Cloud Run

The Docker file is running under Cloud Run
It is only active when someone uses it. However, if there are intensive jobs and it stays active for a long time, I will run out of free tier time. 

With the current Docker file (which includes AnalysisSuite and REACT, etc) when will usage exceed the free tier.

Can I track for each user the amount of time they use and how much memory they use. 
Based on what I have run so far, what would be a good start for 'Free Tier' usage of my interface. 

I definitely want to be informed by Google when I start incurring costs with the interface. Up to now I managed to stay in or close to the Free tier, but I would expect this to change if the interface is used regularly.

*** User Authentication

Should I expand the concept of 'user' (for example keep more data on user)


*** GDBR
What issues do I have to consider with GDPR?

I have a terms and conditions page, and a privacy policy. Do I have to change them for publishing on the web?

*** Cloud Storage and 

*** Licensing

I do not plan (at the moment) to commercialize the use of this interface. 
The only reason for financial concern is the cost of keeping the system running, especially for users that do 'significant' work and start actively using resources.

What would be the best license for this interface? 
My goal is that I get credit for its usage. 
I don't necessarily want people to be able to take my code and sell it.
I would like to encourage co-developement.
If used for research purposes, I just want credit for its role and some financial compensation if it starts to get costly to maintain the interface, which is very likely if it is used widely. 

*** Google Cloud Run
