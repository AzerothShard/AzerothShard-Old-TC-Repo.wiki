The wiki is located at [http://trinitycore.info](http://trinitycore.info).

You are welcome to create an account and help us improve and extend the wiki.

Read http://www.trinitycore.org/f/topic/37-the-trinitycore-issuetracker-and-you/ before creating a ticket.  
If you have problems with TrinityCore instalation, read http://www.trinitycore.org/f/topic/1518-trouble-with-your-trinity-install-readme-1st-faqs/

Remember our Requirements are:  
Platform: Linux, Windows or Mac  
Processor with SSE2 support  
ACE ≥ 5.8.3 (included for Windows)  
MySQL ≥ 5.1.0 (included for Windows)  
CMake ≥ 2.8.11.2 / 2.8.9 (Windows / Linux) 
OpenSSL ≥ 1.0.0  
GCC ≥ 4.7.2 (Linux only)  
MS Visual Studio ≥ 12 (2013) (Windows only)

In case you choose Linux, we recommend to use Debian 7, it's the Linux we use to test compilations.  
Remember 4.3.4 branch is alpha, only intended for development, we don't recomend this branch to run a server.  

When creating patches read:  
http://www.trinitycore.org/f/topic/58-wdb-fields/  
http://www.trinitycore.org/f/topic/6-trinitycore-developing-standards/  
http://ariejan.net/2011/07/05/git-squash-your-latests-commits-into-one/  

We suggest you to create one branch for each c++ based fix, on that way you can continue creating more fixes without having to wait to get one fix merged.  
For the sql files of c++ based fixes the naming schema is for example:  
2014_06_12_01_world_gossip_menu_option.sql  
Where 2014_06_12 is the date of the fix, 01_world is it's the 2nd sql created that day for the world database, and gossip_menu_option means it only affects that table, for multiple tables you can use world_misc.sql  
When doing changes to auth or characters database remember to update the base files.  
For sql only fixes create a ticket.