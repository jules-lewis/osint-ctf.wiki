> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 1 - Yes, some images still have Metadata!

Initially, we have a password-protected ZIP file (_2023.zip_), which we're told contains an archive of puzzles. Progression at every stage is by providing an MD5 hash. We're told that to open the first layer of the puzzle, we need the MD5 hash of the word `dive`. I like to use [CyberChef](https://gchq.github.io/CyberChef/#recipe=MD5()) for hashing, as it includes lots of other useful conversion tools. 

> [!TIP]
> **FILE HYGIENE.** Just be careful with ZIP files downloaded from the internet. Hopefully you don't need telling to virus check archives and their contents. (Not suggesting there's anything wrong with The Seint's files, but it's a good habit to get into.)

The first level of the zip file contains four files. One of these is the password-protected zip for the next level, and one is a hint; we will be trying not to use hints. We are then left with an image file, and a text clue:

![seint-ctf-2023-01-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-01-01.jpg)
<br>&nbsp;

> Let's go on a trip again! But where shall we start? I found this postcard from long ago and the view looks promising. But where was this photo taken? Can you help me geolocate the place? In the nearby town, there was a really big event several decades ago. This event had a logo with something very special to the surrounding area on it.
> 
> The key to the next step is the MD5 hash of the latin name (written in lowercase without spaces) of this special thing, depicted on the logo.

With the source of so many of our OSINT images being social media tools that strip metadata, it can be tempting to skip this step when trying to find where an image was taken. Also, with the advent of AI tools, it is becoming much easier to determine where images were taken. For example, [GeoSpy](https://geospy.web.app/) made a pretty good guess from The SEINT's admittedly blurry image above, at least getting the country right: Norway.

Unfortunately, that's not close enough to progress the clue, but The SEINT kindly left EXIF data in the image, which can be uncovered with a number of online tools; I used this one at [jimpl.com](https://jimpl.com/). This helpfully provides the GPS co-ordinates where the photo was taken: [61° 5' 39.57" N, 10° 26' 6.47" E](https://maps.google.com/maps?ll=61.094325,10.43513&z=15&t=m&hl=en-GB&gl=US&mapclient=embed&q=61%C2%B005%2739.6%22N%2010%C2%B026%2706.5%22E%2061.094325%2C%2010.435130@61.094325,10.43513).

This puts us on Lake Mjosa in Norway, opposite a town called Lillehammer. If you're not an old-timer like me, you may need a little Googling to determine that Lillehammer was the host of the Winter Olympics in 1994. I'm not aware of a Latin name for the Olympic rings, so I wondered if there was a bit more to this clue. I did know that each Olympic event has its own emblem and mascot(s), and a bit of searching got me to [the official Olympics page for the Lillehammer event](https://olympics.com/en/olympic-games/lillehammer-1994/logo-design), where the special emblem can be seen:

![seint-ctf-2023-01-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-01-02.jpg)
<br>&nbsp;

It wasn't immediately obvious what the symbol meant, but thankfully it's explained on the official page:

> [The emblem] is composed of a stylised aurora borealis (Northern lights), the five Olympic rings, snow crystals and the title, "Lillehammer '94". The emblem is a development of the aurora borealis symbol used during the candidature phase. It was inspired by contact with nature, the sky and snow. The aurora borealis is a natural phenomenon due to the northerly position of Norway. It has associations of power, great tension and dramatic spectacle. The main colours of the emblem are cobalt blue and white.

_Aurora Borealis_ is already Latin, so paying attention to the instructions for what to hash, I soon had the next zip file open...

### Step 2

Here's what The SEINT has for us next:

> So you found the location of the Norwegian town, good. But where to next? 
> 
> Let's see, what is this strange code here: `4KDB1677355222`? Is it a database of 4K images? Or a date? Or something else? Where can it lead us?
> 
> Once you can link this code to a certain place, I will be waiting for you in the nearby café and having the best squares in the world. 
> 
> As strange as it may sound, you task is to find out what are my squares made of. To uncover the next step, make a hash of the name of the ingredient, written in lowercase.
> 
> Bon appetit!

I'm afraid I'm a bit in the dark on this one. A Google search of the term `4KDB1677355222` simply takes us to Rarotonga Airport in the Cook Islands, but I couldn't tell you why. Even Gemini doesn't seem to recognise the format, and it was a Google result that got me to Rarotonga! Maybe this is mystery for The SEINT to clear up?

Anyway, a Google search of `rarotonga airport café squares` gives us a nice snippet about Café Jireh that answers the question. The Cook Islands seem a long way to go for custard squares, so they must be fantastic!

### Step 3

Here's the next clue:

> Those custard squares were the best! Now it's time for a giant leap over the water and some historical lookup. On October 13th, 2012, something really big happened. It was so big, that it took two days to move it. There was also a strong car involved in the movement. 
> 
> Can you find out the make and model of this car?
> 
> The answer, that will lead you to the next step, is the hash of the make and model of the car, written in lowercase without a space, like this: chevroletcorvette
> 
> Don't forget to make a hash of it.

For some reason, I seemed to remember that Wikipedia has a page of notable events for every(?) day in history, including October 13th, 2012 (I just Googled `wikipedia October 13th, 2012`). Halfway down the page, this looked promising:

![seint-ctf-2023-01-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-01-03.jpg)
<br>&nbsp;

The BBC article referenced on Wikipedia doesn't mention the make and model of the vehicle, but searching for `vehicle that towed Endeavour` was very helpful!

![seint-ctf-2023-01-04](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-01-04.jpg)
<br>&nbsp;

Not surprisingly, Toyota have featured the event in their [marketing material](https://mag.toyota.co.uk/toyota-tows-the-space-shuttle-endeavour/#:~:text=Mission%20accomplished!,the%20streets%20of%20Los%20Angeles.), and the make and model were enough to help me move forward!

### Step 4

> Ah, this was an enormous endeavour! So now we will need some rest. It won't be far from the last spot. Let's go to see a sign with four missing letters nearby. We have to be there on the same day and month, on which the first photo of the first writeup for my 2022 CTF was last modified (in case it's not available, look at the first hint).
> 
> Stand on the last remaining letter of the big sign exactly at the time, mentioned in the song, that Mick and Keith wrote and released in 1997. Then, look in the direction the sun is currently shining from. In the distance, about 700 meters from you, there is a very important animal, a guardian of the vicinity.
> 
> The name given to that animal (not the species, but his first name), written in lowercase and turned into a hash, is the key to the next step.

This is a fairly 'chunky' clue, so let's break it down into chunks!

We know from our previous clue that we're in Los Angeles. The most obvious 'sign' in Los Angeles is the "HOLLYWOOD" sign, and when it was first installed, it was called "HOLLYWOODLAND":

![seint-ctf-2023-01-05](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-01-05.jpg)
<br>&nbsp;

The above image comes from the [Wikipedia article](https://en.wikipedia.org/wiki/Hollywood_Sign) on the Hollywood sign.

I was unable to work out when the first image on the first write-up of The SEINT's 2022 CTF was updated (_I'm not registered on GitLab for one thing_), so I had to rely on my first hint, in `step4-hint.txt`: "In case the first writeup is not available, the date is: December 28th, 2022."

So now I had my date, what about the time?

'Mick and Keith' is a reference to the Rolling Stones, and a search for `rolling stones discography 1997` leads you to the album _Bridges to Babylon_, which only had one single released, _Anybody Seen My Baby_? The lyrics to this include a time in the refrain:

> Close my eyes <br>
> It's three in the afternoon <br>
> Then I, I realize <br>
> That she's really gone for good

So, now all we need to know is what direction the sun is at 1500hrs on 28th December 2022! Luckily, there is a tool for that, [Suncalc](https://www.suncalc.org/#/34.1341,-118.3212,16/2022.12.28/15:00/1/1)! this site will show you the location of the sun and moon for any date and time, at any location on earth, and following this link will show you how the correct location, date and time:

![seint-ctf-2023-01-06](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-01-06.jpg)
<br>&nbsp;

About 700 metres away, in the direction of the sun, is the Innsdale Trailhead, where we find our guardian animal, whose name can just about be made out...


![seint-ctf-2023-01-07](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-01-07.jpg)
<br>&nbsp;

Hashing that name opens Step 5, which is covered in the next part.

---

[Next](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2023-CTF-%E2%80%90-Part-2)

---