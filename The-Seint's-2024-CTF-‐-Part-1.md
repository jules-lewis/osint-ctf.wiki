> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 1 - Yes, some images still have Metadata!

Initially, we have a password-protected ZIP file (_2024.zip_), which we're told contains an archive of puzzles. Progression at every stage is by providing an MD5 hash. We're told that to open the first layer of the puzzle, we need the MD5 hash of the word `start`. I like to use [CyberChef](https://gchq.github.io/CyberChef/#recipe=MD5()) for hashing, as it includes lots of other useful conversion tools. 

> [!TIP]
> **FILE HYGIENE.** Just be careful with ZIP files downloaded from the internet. Hopefully you don't need telling to virus check archives and their contents. (Not suggesting there's anything wrong with The Seint's files, but it's a good habit to get into.)

### Step 1

Assuming you open the first zip file, you have a clue, an image, and a couple of files containing hints. Here’s the first clue:

> Beep! - another email arrived. A bargain sale again, a meeting reminder or maybe this time someone wanted to write to me personally about something more interesting than lower prices, new offers or another time wasting things? I looked at the screen and noticed that the new mail stayed in the Inbox folder. That could mean only two things: either my filters were failing or the message was really meant for me to read. It was the latter this time which made me smile. And when I looked at the Sender’s name, my eyes opened even more. It was an email from my friend, who’s adventures I’ve been tracking a couple of times. My friend didn’t write normal emails, oh no, but liked riddles and non-direct stories. I couldn’t do anything else but to start reading. If you would like to read and follow this adventure with me, here’s the tale:
> 
> And so the adventure ends. We have just arrived at the airport after a long and interesting journey. I took a picture here. They say you never really appreciate the adventure until it’s over. The last flight of this journey went smoothly and lasted exactly as long as it was scheduled. I personally appreciate when the airlines go by the schedule, but this time I had to stop watching a movie I always wanted to see when we were landing, I started watching it as soon as we started the flight and hoped that it would last a few minutes longer, but this time it didn’t and I will have to find out what was the meaning of ‘Rosebud’ later. And I was so close to finding it out on the plane. But this wasn’t the only plot twist during the journey, no! There were more of them. Do you want to hear them? If so, the next story is guarded by the name of the city we were flying from. Can you tell what the name is?
> 
> The password to the next step is the MD5 hash of the abovementioned city name written in lowercase.

To my mind, this means we need to find out two things:

- what is the destination airport?
- what is the film referred to, and its running time?

Then, using that information, can we work out where the flight originated?

Starting with the film, most people will know that this is a reference to one of the greatest films of all time: Citizen Kane. This can easily be found to have a running time of just under two hours.

How about where the flight ended? We get a fairly featureless image as a clue, which I’ve cropped below to make it even more featureless! It does have an unusual word (for an English speaker) and some fairly distinctive design elements in the signs:

![seint-ctf-2024-01-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-01-01.jpg)
<br>&nbsp;

Herrer is Danish for ‘Gentlemen’, so now we know our destination is in Denmark.

Googling `airport denmark gate "B8"` shows us that the airport is likely Copenhagen (for people new to Google operators, putting ‘B8’ in quotation marks means that it must be included in the result).

A bit of searching on Google Images reveals that the distinctive visual design does appear at that airport:

![seint-ctf-2024-01-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-01-02.jpg)
<br>&nbsp;

This is quite a busy airport, but The SEINT has left us a couple more clues, in the metadata of the image. It’s unusual to find metadata in images that crop up in real investigations, because social media platforms tend to strip them. But it never hurts to check images you find elsewhere. There are lots of tools around, but since the demise of Jeffrey Friedl’s lovely online tool, I now rely on [Jimpl](https://jimpl.com/). It has a pretty clean interface and had no trouble extracting the date and time The SEINT’s friend took their photo:

![seint-ctf-2024-01-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-01-03.jpg)
<br>&nbsp;

Copenhagen, like many other airports, has an arrivals checker, but unfortunately it doesn’t go back to last August. However, there’s nothing wrong with [checking an upcoming Wednesday](https://www.cph.dk/en/flight-information/arrivals?date=29%20%2F%2001%20%2F%202025&time=12), in case schedules have stayed the same:

![seint-ctf-2024-01-04](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-01-04.jpg)
<br>&nbsp;

There are a couple of cities here that could fit the bill for a flight of under two hours, so in the end I had to settle for a bit of trial and error. It took a few attempts, but I eventually plugged `paris` into CyberChef and unlocked Step 2!
---

[Next](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-2)

---