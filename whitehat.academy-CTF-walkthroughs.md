### CTF #1

**Scripting Challenge: Counting Holes**
See https://github.com/jdasinger/random/blob/master/ctf_1.py

**Social Engineering Challenge: Call me maybe**

Challenge Description: "Sometimes the answer is right in front of you".
+ Taking the hint literally, I looked around the room and noticed a sticky note attached to the organizers laptop at the head of the room which read "If blocked call ###-####"(a valid phone number). 
+ When called, a message said "you are not authorized to receive this flag". 
+ Taking a cue from the word "blocked" on the sticky note, we used *67 to block caller ID and when called the number back which then gave us the flag.
+ Note: the organizer noted that my solution was something like a "fail open" solution. The "social engineering" solution was to ask one of the organizers to use their phone to call the number. If called from one of the correct whitelisted numbers the flag would also be produced. 

### CTF #2

**Scripting Challenge: Choose a strong password**
See https://github.com/jdasinger/random/blob/master/ctfsolution1.py

**Scripting Challenge: Count von Count says a a a ...**
See https://github.com/jdasinger/random/blob/master/ctfsolution2.py

**Social Engineering: You used to call me on my cell phone**  
Challenge Description: Drake has moved to Encinitas, CA to get away from it all. Contact him at OGBLING for the hookup. 
+ I looked up the area code for Encinitas, CA and converted the 7-character string to it's corresponding keypad number to get 760-642-5464. 
+ Calling the number the message was "If you're hearing this it's too late, try the advice of track #8." I just looked on wikipedia at the #8 track listings for several Drake albums to find a track called "Star67" on his album "If you're reading this it's too late". Didn't realize until after the fact that "if you're hearing this it's too late" was a clue. But anyway...
+ Using *67 to block caller ID and calling the number back revealed a message that said something about messaging drake from your real number. 
+ Sent a text "Give me the flag", and received a text back that said "Tell me that you miss me." Texted back "I miss you" and received a text back with the flag. 

**Web Challenge: Old School**  
Challenge Description: ww.whitehat.academy  
+ Clicking the link takes you to a page which says "Sorry, you're not allowed here. This service only supports netscape navigator".
+ Using Burp Suite from a Kali linux VM, I captured a request, sent it to Repeater and modified the User-Agent header to the Netscape Navigator user-agent string. 
+ The site now returns "It looks like you came from https://ctf.thehackerground.com/challenges. We only accept visitors via WebVan.com"
+ Going back to Burp I changed the Referer header to WebVan.com. Going to the site with the new referer set reveals a completely black webpage. 
+ Viewing the source of the page reveals a meta tag in the head containing the flag. 

