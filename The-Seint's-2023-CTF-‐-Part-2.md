> [!WARNING]
> **SPOILERS AHEAD!** This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Step 5

Here's the clue:

> Now it's time to move on. Let's change the continent and meet some friends. They started their road trip from San Diego, through Barcelona, heading to Valencia. We are heading from Valencia, on the same route, but in the opposite direction. We ride our cars with roughly the same speed, so we shall meet in the middle, after driving 154 miles.
> 
> Can you look into the map and tell the name of the town we will be meeting in?
> 
> The name of the town, written in lowercase and turned into a hash, is the pass to the next step.
> 
> Look out for the traps on the road described above! :)

Given that we are in a puzzle, we can probably rule out Spain, which is the obvious place to look. And "let's change the continent" means we don't need to look in North America. Are there any other possibilities?

According to [Wikipedia](https://en.wikipedia.org/wiki/San_Diego_(disambiguation)), there are several countries with places named San Diego: Argentina, Colombia, Spain, United States, Venezuela. The only crossover with [Barcelona](https://en.wikipedia.org/wiki/Barcelona_(disambiguation)), outside Spain and the US, is Venezuela. So let's have a look there...

There are at least two places named San Diego in Venezuela, but only one of them makes the journey linear, and approximately the right length:

![seint-ctf-2023-02-01](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-02-01.jpg)
<br>&nbsp;

Google Maps tell us this journey will be 496km/308mi! And picking through the details of the journey, we see that halfway along is the town of Marizapa, our answer. Remember to convert this to lower case, and [generate an MD5 hash in CyberChef](https://gchq.github.io/CyberChef/#recipe=MD5).

### Step 6

The next clue is the final one; this time we get a picture along with the clue:

![seint-ctf-2023-02-02](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-02-02.jpg)
<br>&nbsp;

> This is the last part of our journey around the world! It's winter time and everybody's looking for Santa. Are these guys also wishing to see his sleigh in the sky? What can they be looking at?
> 
> The name of this thing they are looking at, written in lowercase and without spaces, turned into a hash, is the key!

[Yandex Image Search](https://yandex.com/images/search) wasn't much help with the overall picture. Bing Images wanted me to look at Japanese biker gangs (!), and Google Lens wasn't much help either. Zooming in on the street sign in Yandex confirmed the image is from Japan, however. Time to zoom in a bit more...

The licence plate on the yellow car matches [the format used in Japan](https://en.wikipedia.org/wiki/Vehicle_registration_plates_of_Japan):

![seint-ctf-2023-02-03](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-02-03.jpg)
<br>&nbsp;

The only writing I can see in the image is on the building with the multi-coloured panels, where I can make out the word "VIGOR" on a sign, and the partial words "SUM_" and "Bar_" on the window. The second storey window looks to be full of bottles. If I had a bit of local knowledge, I might have known that SUM_ was likely Sumida, a distinct area within Tokyo. Unfortunately I didn't know that, so I spent a long time on search engines looking for `vigor+bar`, `vigor+sum+bar+tokyo` etc., without really getting anywhere. Eventually, I zoomed in on the very faint Kanji on the sign to the right of the second storey window:

![seint-ctf-2023-02-04](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-02-04.jpg)
<br>&nbsp;

I knew that Google Lens can read text from images, but really doubted that it would manage on something with such poor resolution (in the original image, this is TINY!). I thought about tracing over the letters to try and make it 'easier' for Google, but in reality I was likely to make it more unreadable. In the end, I thought I'd try it in Google Lens anyway, and a minor miracle happened:

![seint-ctf-2023-02-05](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-02-05.jpg)
<br>&nbsp;

Not only could it read the text, but it had the location already cued up for me in Google Maps! And here it is without a lamppost in the way:

![seint-ctf-2023-02-06](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-02-06.jpg)
<br>&nbsp;

The neighbouring building has been renovated beyond all recognition, but [Sumida Vigor](http://sumidavigor.com/) is unmistakeable. Being in Street View made it really easy to spin around and see what the motorcyclists were looking at, but it really pops in the 3D view:

![seint-ctf-2023-02-07](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-02-07.jpg)
<br>&nbsp;

This is the [Tokyo Skytree](https://www.tokyo-skytree.jp/), which is now the 94th reason I really want to go to Japan! Off to CyberChef to create the hash, which I confirmed by using it to open `step7.zip`, to find the finisher's badge:

![seint-ctf-2023-02-08](https://github.com/jules-lewis/osint-ctf/blob/main/src/img/seint-ctf-2023-02-08.jpg)
<br>&nbsp;

Thanks again to The Seint for a great little challenge! You should probably bookmark their [GitHub repo](https://github.com/seintpl/osintquiz) if you want to take part in the next one...

---

[Previous](https://github.com/jules-lewis/osint-ctf/wiki/The-Seint's-2023-CTF-%E2%80%90-Part-1) 

---