# How to use FlexiReports


![Manifest Reports-Page-2 drawio (2)](https://github.com/taqtile-us/FlexiReports/assets/131950264/678238ca-671f-4e4c-b9c3-d8dcc3373f0b)

# How to connect FlexiReports to your App

**FlexiReports** is a reusable component that can be connected to a variety of different Apps.

One of the possible ways to connect **FlexiReports** to your App can be illustrated by the following scheme:

![Screenshot 2023-08-07 at 15 20 24](https://github.com/taqtile-us/FlexiReports/assets/131950264/908f0d5e-8f20-4e86-a861-d96143962513)

In this example, the User of Manifest App sends a get Report request to the Web Server that redirects that request to the Manifest Business Logic Server. This Server gets the needed Data and Template from the Database and sends it to **FlexiReports**.

After that **FlexiReports** generates the requested Report, that is transferred to the initial User.