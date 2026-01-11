### Intro

This is a walkthrough of an OSINT CTF set by The SEINT in a GitHub repo you can find [here](https://github.com/seintpl/osintquiz). Unless there are any surprises later on, each stage is nested inside a zip archive that is unlocked by solving the previous stage. Each layer is password protected, the password being an MD5 hash of the previous stage’s answer.

> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 2 - The day the music died

Step 2 only contains a text clue, along with a hint we’ll try not to use.

``` text
The name of the place from the previous task is a name of a song by American 
singer and songwriter. The lyrics mention something that happened several 
years before the song was released. In the place the lyrics refer to, there 
is a little structure made of three similar elements. What are the second and 
third word mentioned on that particular part of the monument, as well as on a 
pole standing nearby, a little to the right of that monument?

The password to the next step is the MD5 hash of the answer (use small 
letters only and separate the words with a space before making the hash).
```

The first step of the clue is solved with either general knowledge, a browse through your Spotify library if you’re as old as me, or a simple Google search like `American Pie song lyrics`. Without getting into Copyright issues and republishing the lyrics here, it’s clear the song is about "the day the music died". What event could that possibly be?

Google to the rescue once more, and we soon end up at a [Wikipedia article](https://en.wikipedia.org/wiki/The_Day_the_Music_Died) that explains that "the day the music died" is the day in February 1959 that Buddy Holly, Ritchie Valens, and "The Big Bopper" J. P. Richardson were killed in the same plane crash, along with their pilot.

Our clue goes on to tell us we need to find a monument at the spot of the crash, made of three similar elements. Here again, we’re in Google, this time with an image search:

![seint-ctf-2021-02-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-02-01.jpg)

The circled image elements are clearly what the clue is referring to, and thankfully there are a couple of images that are large enough to zoom in on the relevant disc ("_the second and third word_"):

![seint-ctf-2021-02-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-02-02.jpg)

So we appear to have our answer, "Peggy Sue". However, an important part of OSINT is verification. The internet is full of stories of suspects being misidentified by over-eager amateur sleuths who don’t take the trouble to verify their theories. The SEINT has given us a way to verify the answer (besides simply trying the hash), which is to see if the name is also found "_a pole standing nearby, a little to the right of that monument_".

Sadly (but handily from a research point of view), "Buddy Holly crash site" is a named place on Google Maps, and we have a recent Street View 360 of the memorial. Sure enough, a pole can be seen to the right of the monument, and we can zoom in on that (_tip: Zoom in and out of Street View images with your mouse wheel_):

Sure enough, we’ve got our confirmation:

![seint-ctf-2021-02-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-02-03.jpg)

And hashing `peggy sue` gets us our password for Step 3!

### Step 3 - Hawaii

Once again, we just have a text file and a hint. Let’s try not to use it.

``` text
The word written on the monument from the previous step - Coral - was the same 
as the name of the organisms that can be found in Hawaii for example. Among 
these islands there is a luxury resort named after the wife of a mythical 
Hawaiian fisherman and navigator. In the northern side of that resort there 
is a part of a beach which has its own name. On that beach, there is a large 
warning sign with different kinds of Cautions and warnings. What kind of 
animal is the first caution phrase warning about? What is its Latin scientific 
name?

The password to the next step is the MD5 hash of the answer (use small letters 
only before making the hash).
```

Once again we’re off to Google. It’s worth breaking down, at least mentally, what the distinct elements are, as searching on the whole paragraph isn’t going to get us anywhere. Here’s how I broke it down, and the order I searched:

The word written on the monument from the previous step - Coral - was the same as the name of the organisms that can be found in Hawaii for example. Among these islands there is a (3) luxury resort named after (2) the wife of a (1) mythical Hawaiian fisherman and navigator. In the (4) northern side of that resort there is a (5) part of a beach which has its own name. On that beach, there is a (6) large warning sign with different kinds of Cautions and warnings. What kind of animal is the first caution phrase warning about? What is its Latin scientific name?

Search 1 got me to **Hawai'iloa**, and "wife of Hawai'iloa" returned **Hualalai**. Searching for `Hualalai resort` was a hit, and Google kindly provided the following map card on page one of the results:

![seint-ctf-2021-02-04](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-02-04.jpg)

Could we have got lucky? North of the resort is a beach named Kumukea Beach, so let’s see if Google has any images of a sign in Google Maps. Sure enough, we’re soon at the following:

![seint-ctf-2021-02-05](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-02-05.jpg)

And zooming in on the sign, we find the first animal we’re warned about:

![seint-ctf-2021-02-06](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2021-02-06.jpg)

As we all know (_yeah, I looked it up_), the Man-O-War is a jellyfish, whose Latin name is _Physalia Physalis_. So it’s off to CyberChef again, and we have our hash for the next step.

---
