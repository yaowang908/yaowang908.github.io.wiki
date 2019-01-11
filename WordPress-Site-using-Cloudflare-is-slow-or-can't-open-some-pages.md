This problem is out there for a few days, since our new website launched. I've been searching and asking our web host customer support, but no luck.

# Problem description:  
* You can see some 522 error in developer tool
* Page is blank or slow

After a while, I finally realized that all the 522 links have a path version control!

# Solution
* Go to Cloudflare>caching>Caching Level>ignore queries

Then problem solved!
