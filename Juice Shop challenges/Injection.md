# Injection
This is going to be the different challenges from the Injection tab.

I'm following the chapter "Understanding Website Application Security" from "The Ultimate Kali Linux Book Third Edition".  It gave me the first one, finding the score board.  I almost assume that one is more of a "if you look up anything about this, you'll find the score board" type of OSINT as well as burp suite crawls in navigating the website.

First up was the Login Admin Challenge.

![Login Admin Challenge](Images/SS01.png)

First thing first when working with web apps, we fireup burp suite and set up our foxyproxy.  I'm going to assume you already know how to do that.  If not, I'm sure you can find a quick start guide on the interwebs somewheres.

After some poking around the site, we come across a login page.  Of course, we give it a try.  No luck on the test shot but there never is.  We want the request in burp suite.  So we grab it and send it to Repeater.

![Original Failed Login Request](Images/SS02.png)

Once we get it in Repeater we can send it again and see the response for the failed login attempt.  Let's see first if this is vulnerable to injection at all.  We add a `'` to the end of the email and send it again in the image below.

![Request with the SQL Error](Images/SS03.png)

And look what we get back.  This actually also pinged the challenge "Error Handling" (shown below).  But this actually tells us the sql statement that is going to be used.  Now we can simply craft our exploit and inject it and see if we are successful.

![Error Handling Challenge](Images/SS05.png)

`test@test.com' OR 1=1; --';` - This can go into the email field, inside quotes from burp or just like this in the username field on the site.

![Successful Admin Login](Images/SS04.png)

It works!  Lets try it on the website now.

![Successful Admin Login](Images/SS06.png)

![Successful Admin Login](Images/SS07.png)

As we can see, the injection works as expected and we are now logged in as admin.  After some playing around as well, I found that this also works with the following in the email...

`test@test.com' OR 1=1;`

Turns out you don't need all that extra stuff with this one.  But just this one or any of them?  This has been my hardest struggle with injection, especially when it involves SQL.  There are so many flavors and whatnot that it's hard to pin down which syntax will work and which won't.  