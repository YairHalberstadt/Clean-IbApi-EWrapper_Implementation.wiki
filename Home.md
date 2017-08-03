Welcome to the Clean-IbApi-EWrapper_Implementation wiki!

The short, Medium, and Long Term Aim Of this Project is to make the IB API far simpler and more intuitive to use.

In the Short term that's done by keeping the existing API but providing an extremely clean implementation of the Ewrapper class.

This class picks up messages that are returned from IB after a request.

What has been done so far:

>In order to avoid having any of the Program Logic in the EWrapperImpl Class, The EWrapperImpl Class does not do anything >with the messages it receives. Instead it invokes an event. Classes can listen for the events they're Interested in and >they will have to check whether the reqid is one that is relevant to them

>A number of useful methods/features have been added to the EWrapperImpl class, such as automatically  requesting the next order ID if a message is received that duplicate order IDs were used, and having a method that simplifies starting the connection to IB.

Next Steps:

>Simplifying the requesting system so that an id is not needed for a request. Instead A token is returned after a request is made, and objects listening to events can check the token sent in the event against their own to see if the message is relevant to them.

>Adding in more useful utilities to make the class easier in general.

>Anything else I or anyone else can think of.

If you want to join in feel free! And please let me know if you have any suggestions/recommendations.