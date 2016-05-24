#Context

In France, each Driver gets a credit of 12 points when he gets his driver licence. When he makes an infraction, he loses an amount of points (depending on the infraction type). When a driver runs out of points on his driver licence it gets cancelled and he must go through the whole driver licence learning again. The success rate of the driver test is only 60% and it takes a long time so it's a pain.

When a driver doesn't make any infraction for a certain amount of time, he gets some points back (not everything). But still, it takes months before getting the points back and any other infraction makes you wait again for months. Many people began to drive without any licence in France. 

In order to solve this critical situation, the state created private formation centers in which you can get some points back in exchange of following a 14 hours formation. This formation is mostly a sensitization to the road dangers. The formation is made by a psychologist and a guy with a "BAFM/BACRI" accreditation and is limited to 20 people by formation. As it's provided by private centers, it costs money of course.

# Project Description

The goal of the project is to create 3 products : 
+ A website for people who are looking for a formation and a formation center nearby. 
+ A backoffice for formation centers where they can manage their formation and almost everything for their day to day business
+ An admin platform where we can follow our website KPIs 

There's already some concurrency on the market. Our goal is to provide a better tool for both clients and formation centers. It will also have to be efficient on it's natural SEO to get on top of Google results.

# The website

The website is the landing platform for all the clients that are looking for a formation. The website should be clear and efficient. 

The search part should present the results on a map like moderns website as Airbnb. The main criteria for the client is the location, the date and the formation price.

Once the client has found a formation that suits him, he should be able to make his reservation and pay online. The money will be managed by the tool Mangopay in which each formation center will have a wallet. We will take a percentage on each reservation.

When a client makes a reservation, he should provide all his contact information and driver licence information. It's not necessary to create an account. The reason is a driver can only take 1 formation max per year. 

The website should also display some descriptive information and a contact form. The website should seem trustful.


# The formation center backoffice

The goal of this backoffice is double : 
+ First, it should makes it possible for formation centers to create locations and formations plannings so clients can make a reservation
+ Second, it should provide a day to day tool for them to manage their resources (psychologists, BAFM/BAFCRI) and more globally almost everything in their business.

The formations centers will have a generic login and might be created only by administrators at first. Once on the backoffice, the formation center manager can create operators logins who should be able to connect to the backoffice as well.

A formation center should be able to manage : 
+ His operators (for backoffice access purpose / login)
+ His formations (plan a new formation, edit a formation or delete one)
+ His locations (a formation center may have different addresses)
+ His human resources
+ His bills (we will provide a bill for all the amount we took as a percentage / one bill per month).


# Admin platform

The goal of the admin platform is to provide a few tools to manage the whole service. 

We should be able to create formation centers and their associated logins. 

We should be able to access the service KPIs (to be defined) and the website analytics statistics (probably with Google Analytics).

 
 




