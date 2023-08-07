# How to use FlexiReports


![Manifest Reports-Page-2 drawio (2)](https://github.com/taqtile-us/FlexiReports/assets/131950264/678238ca-671f-4e4c-b9c3-d8dcc3373f0b)

# How to connect FlexiReports to your App

**FlexiReports** is a reusable component that can be connected to a variety of different Apps.

One of the possible ways to connect **FlexiReports** to your App can be illustrated by the following scheme:

![Screenshot 2023-08-07 at 16 16 40](https://github.com/taqtile-us/FlexiReports/assets/131950264/e5bbb1b7-6d44-4382-9e88-d4e32d282602)

In this example, the User the App sends a get Report request to the Web Server that redirects that request to the Business Logic Server. This Server gets the needed Data and Template from the Database and sends it to **FlexiReports**.

After that **FlexiReports** generates the requested Report, that is transferred to the initial User.