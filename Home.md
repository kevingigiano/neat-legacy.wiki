## Background
About 4 years ago, my wife purchased the Neat Desk Scanner for me as a Christmas gift.  At the time it cost somewhere in the neighborhood of $450.  The exact model she got me is a ND-1000.  Unfortunately, I got busy and never got around to using it.  Fast forward to tax season 2019. I have a mountain of receipts I need to scan in. I had also been looking for a quick way to scan in lots of old pictures.  After some quick searching on Amazon for a suitable product, I remembered I had a Neat Desk scanner.  Great!  Problem solved.  I finally have a use for this fancy scanner and my wife can stop giving me a hard time that I didn't like her gift (I am notoriously hard to buy gifts for).

The version my wife purchased was the "Mac" version, but I was feeling too lazy to drag my Mac Mini into my office.  So I got to work unboxing my 4 year old gift and plugged it into my Windows 10 development laptop.  I knew damn well that the only difference between the Mac version and the Windows version was the included software.  No sweat, I figured I would just go to the Neat website and download a copy. Seamed simple enough.

![Unpacked and Installed!](https://github.com/kevingigiano/neat-legacy/blob/master/scanner-installed.PNG)

## Legacy Turd
After a bit of digging on the Neat website (https://www.neat.com/), I found a lot had changed.  Neat had decided to abandon their software and completely move to the cloud.  Part of their new business model was to charge a subscription fee to use their software.  The subscription (https://www.neat.com/plans-pricing/) is anywhere from $80/yr-$250/yr, and that is on top of the $400-$600 you have to shell out for their fancy scanner.  Neat had discontinued the desktop version of their software and now refers to it as "Unsupported Legacy" (https://support.neat.com/helpcenter/legacy-support/).  In fact, they stopped providing downloads of said legacy software sometime in 2018.  

### Plain Jane
They do provide basic drivers and a very vanilla desktop scanning application with no bells or whistles.  What I needed was a way to scan in lots of receipts and turn them into a single document. This plain Jane version just wasn't going to cut it.

After a bit of research, I found a copy of the last incarnation of Neats legacy software.
* [http://techmatetips.com/neat-desktop-software-v5-7-1-download/](http://techmatetips.com/neat-desktop-software-v5-7-1-download/)
* Backup copy (Thanks Ryan): [https://github.com/rashaunny/Neat-Receipts-Desktop-Leagacy-v5.7.1](https://github.com/rashaunny/Neat-Receipts-Desktop-Leagacy-v5.7.1)

I run through the process to install the software and am ready to get my giant pile of receipts scanned.
Upon opening the Neat Desktop software first time, I am greeted with this monstrosity of a message:
 ![WTAF?](https://github.com/kevingigiano/neat-legacy/blob/master/login.PNG)

### So now here I am.  $450 scanner and you're telling me that I have to spend no less than $80/year to use it? ....................... Ahhhh, No.  You can go F@ck yourself. 

***

## Research
After doing a bit more research I come to find that Neat has decided to basically give the middle finger to anyone who ever purchased their products.  The list of complaints are stunning:
* [https://www.consumeraffairs.com/document-scanners/neat.html?page=12](https://www.consumeraffairs.com/document-scanners/neat.html?page=12)
* [https://www.bbb.org/us/pa/phila/profile/computer-software/the-neat-company-inc-0241-45556105/customer-reviews](https://www.bbb.org/us/pa/phila/profile/computer-software/the-neat-company-inc-0241-45556105/customer-reviews)

Neat claims that you can still use the legacy software without any problems.  This is only true if you have an existing account. I never had an account as it took me 4 years to unpack mine.  My window to create an account was long gone.  To make things even worse, Neat provides zero support for anything legacy related, including creating accounts.  The comments on the consumer affairs site made it clear I would get no help from Neat.

## Get To Work
At this point, I am pissed.  I feel ripped off and taken advantage of.  After sulking for all of 5 minutes, my inner hacker kicked in.  No, I'm not going to take it.  I am going to make their sh!tty software work the way it was supposed to 4 years ago.  
My task is simple:

* Figure out where the login dialogue is created and removed it.

Now in the past, I had done this type of thing using a really awesome tool called Resource Hacker.
* [http://www.angusj.com/resourcehacker/](http://www.angusj.com/resourcehacker/)

For some reason, I just wasn't finding any resources that could edit.  After further examination of files laid down on my Windows box, I soon realized this was a .Net application and Resource Hacker wasn't going to cut it.  

## Digging Further
It has been a while since I have done any serious .Net development.  Even just a few years ago, disassembling a .Net application was a relatively simple thing.  The only problem with the tools I was vaguely familiar with, was they let you see some of the code, but often the method and variable names where obfuscated.  This made it hard to make sense of what you were looking at.  The other problem I would have was not being able to make permanent changes to disassembled code without re-compiling everything.  This is especially futile in a situation like this where you don't have complete source code available.

So I did a bit more searching and came across an absolutely awesome open source tool:
* [https://github.com/0xd4d/dnSpy](https://github.com/0xd4d/dnSpy)

This tool that was able to:
* Disassemble a .Net program
* Preserve meaningful names of all code artifacts
* Make "on the fly" changes to disassembled source
* Step through disassembled source, including changes
* Save disassembled source to make changes permanent

## Pay Dirt!
After a bit of poking around, I was able to identify the offending chunk of code responsible for keeping me from using my scanner the way it was originally intended:

![Bad Code!](https://github.com/kevingigiano/neat-legacy/blob/master/offending-code.PNG)

Here is what it was doing:
1. First, this piece of crap would refuse to run unless you had a working network connection to ensure it could call home during next step.
2. Next it would then validate you had a valid Neat account in the "cloud".
3. If those 2 cases were met and some other minor validations, wallah, the software would work.

## The Fix
What I did was comment out the steamy road block of code shown above and clicked save.
![Cleaned up!](https://github.com/kevingigiano/neat-legacy/blob/master/new-run-method.PNG)

## It's Alive!!!!
Now, when I launch my patched (de-turdified) version of Neat's legacy software, it works as intended!

![No, I will not use your cloud!](https://github.com/kevingigiano/neat-legacy/blob/master/working.PNG)

* I also made a minor change to disable a sync dialogue that would prompt when first launching.  It didn't stop me from using the software, but was none the less, annoying.  I have no intention of ever wanting to synchronize, so that feature is effectively disabled.  One other minor change I made was removing  some initial logging that would cause the application to immediately crash.  Aside from that, this thing runs like a champ!

## Conclusion and Credit
Not everyone wants the promises of cloud driven snake oil.

Innovation is good and doesn't require cannibalizing or punishing your existing customer base.

* Checkout the read me for instructions on how to deploy: (https://github.com/kevingigiano/neat-legacy).
* Super big thank you to https://github.com/0xd4d for creating dnSpy!!!!!!!

