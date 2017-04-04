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

**Web Challenge: Motherland**
Challenge Description: motherland.whitehat.academy  
+ Clicking on the link reveals some russian text that when translated via google translate says "Caution! This site is for russians only. You are not from Russia".
+ I tried a couple things unsuccessfully like changing language encoding and geolocation tags in Chrome dev tools.
+ Then I tried finding an only web proxy that would give me a russian IP address. Had a little problem finding one that would return the actual page and not just a rendered version. 
+ Viewing the url through a russian proxy returned a page with the russian for "Yes". 
+ Viewing the page source revealed a comment with a Base64 encoded string. Using a python prompt I decoded it with the base64 module to reveal the flag.

**Web Challenge: Onions and cookies**
Challenge Description: Peel back the layers for a well-deserved dessert. ppkdypemdjp2xlqr.onion
+ knowing the .onion indicates a Tor hidden service, I opened a Tor browser navigated to the address. 
+ The page says "You must give before you can get. Try posting some data of your own. 
+ My first thought was just to send a POST request with curl but wasn't sure how to funnel that request through the Tor browser from the command line. I ended up googling for a javascript POST example, added the correct address to the source and dropped it in a .html file, then loaded the page in the Tor browser and made the POST request. 
+ After sending the post the response said "Good job! Have a cookie!". Looking in the headers with dev tools revealed a cookie with a binary string. I used an online binary to ascii converter to reveal the flag. 

**Steganography: Don't ascii me!**
Challenge Description: Who needs variable width fonts anyway. Enjoy the attached artwork. Downloadable file.
+ looking at the file it contained a bunch of random characters and spaces. Taking from the clues that it's ascii art I tried just loading it in a browser and playing with the browser size and fonts to try to get the art to appear correctly with no luck. 
+ I decided to just try getting an idea of what's in the file by opening it up in vim. Wondering if some of the characters were obfuscations I first removed all the repeated colons with a sed find-and-replace operation. Then removed all the whitespace as well. At this point with just the A-Z characters in the file I could read a string like "AAAAAArrrrrrttttIIIIIIsssssIIIIInnnnEEEEEEEyyyyyyeeeeeooooofffBBBBBeeeeeehhhhhooooolllldddeeeerrr". Removing the repeated letters gave the flag "ArtIsInEyeOfBeholder". 
+ The "official" solution actually revealed the flag as an ascii art image by making a python dictionary of character frequency, noting that the least frequent character was the pipe character, deducing that it's a pipe-delimited file, then removing all the pipe delimiters which reveals the flag as ascii art. 