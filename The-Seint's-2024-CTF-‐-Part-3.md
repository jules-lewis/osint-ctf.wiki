> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 3

Today’s puzzle was pretty challenging, and underlined the need for perseverance in OSINT. Sometimes you can narrow down your solution field, but from that point on it’s an exhaustive search until you find what you’re looking for. One advantage of a CTF is that you absolutely know the perseverance will pay off; in a real investigation you can spend hours down a rabbit hole for no reward.

We start off with an image and a clue:

![seint-ctf-2024-03-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-03-01.jpg)
<br>&nbsp;

> My friend hasn't written since the last time we spoke about snails on the Portuguese coast. I was a little concerned, so I wrote a quick message and asked if there was some kind of new adventure going on. The reply came almost instantly, but… As always, it wasn’t a normal message. It was just a photo with some hills and woods. So again, to know where my friend was travelling, I had to do a little search. Will you help me? Along with the photo, there was also a question:
>
> _What were the words written there, just right next to the snake, in the year of that animal?_
>
> The two words, translated to English and written in lowercase, without a space are the answer. Turn them into an MD5 hash to get to the next step.

Other than the text on the flag, I had little to go on, except that we are looking at a hilly wooded scene. Google Lens has a nice tool for translating text in an image, but even that was struggling, so I gave in and read a hint:

> The flag position changes while the wind blows. Sometimes it blows from one direction, and sometimes it blows from the opposite side.

That was a big help, and I realised that the text might be back to front…

![seint-ctf-2024-03-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-03-02.jpg)
<br>&nbsp;

… and finally, I was able to make progress with Google Lens:

![seint-ctf-2024-03-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-03-03.jpg)
<br>&nbsp;

Google Maps shows that Nachikatsuura is a pretty large area (about 70 square miles), mostly hilly and wooded! However, we have the flag and a very scenic view, so presumably we are some sort of attraction, and the main attraction in the area is the Kumano Nachi Taisha shrine, a place of pilgramage for at least 800 years. It’s part of the Kumano Kodo UNESCO World Heritage Site and has an amazing waterfall, so there is no shortage of images in Street View.

This is where the zooming and clicking begins, firstly to try and establish whether the photo was taken at the shrine. Eventually, I stumble across an image that shows a flag in a very similar style to the one in the clue:

![seint-ctf-2024-03-04](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-03-04.jpg)
<br>&nbsp;

I then find a view that confirms we must be in the same place as where the clue photo was taken:

![seint-ctf-2024-03-05](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-03-05.jpg)
<br>&nbsp;

So now I am looking for a snake, and something to do with the ‘year of the snake’, i.e. the Chinese astrological calendar. In the movie of me completing this step, we would now watch a long timelapse of me clicking around the whole temple site until I finally stumble across this chap, in a photo taken in 2012:

![seint-ctf-2024-03-06](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-03-06.jpg)
<br>&nbsp;

The last year of the snake was in 2013, so more clicking ensued…

![seint-ctf-2024-03-07](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-03-07.jpg)
<br>&nbsp;

The dragon has been moved, and is now a rooster! (2016) More clicking…

Eventually, I stumble across the snake…

![seint-ctf-2024-03-08](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-03-08.jpg)
<br>&nbsp;

Incredibly, Google Lens was still able to translate a photo of that quality, and I finally had the words I was looking for:

![seint-ctf-2024-03-09](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2024-03-09.jpg)
<br>&nbsp;

Of course, some eagle-eyed readers will have already noticed that these two characters, 開運, appear in all the ‘year of…’ images, as they represent the traditional 'good luck' message for New Year!

Anyway, all CyberChef wanted was `goodluck` and I was (_finally_) on to Step 4!

---

[Previous](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-2) | [Next](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2024-CTF-%E2%80%90-Part-4)

---