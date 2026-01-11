### Intro

We all have different learning styles. I'm one of those people who learns best by looking over someone's shoulder while they're doing the thing I want to learn. I don't need to be physically looking over their shoulder; a video or written walkthrough works just as well. This is largely how I learned OSINT, by reading and watching other people do it.
Over the years I've become more and more convinced that to be good at OSINT, you need a lot more that a reliance on tools. There is a seemingly infinite collection of OSINT tools on the web, and I have given up many attempts to collect and curate them (others have done a much better job, see footnotes below). Many tools work really well and might still be working in month or two when you need them again. On the other hand, with the endless updates to many of our favourite sources of information, especially social media sites, APIs get altered and the tools that rely on them start to to break. You can find a lot of dead links to once great OSINT tools, and that's no fault of the developer(s) that built them; it's simply that the internet is constantly changing.

So what does it actually take to become adept at OSINT? There are already some great articles on this, which I'll try to dig up and link to at some point, but in a very brief summary (that I'll no doubt add to along the way), here are a few skills a good OSINT researcher needs:

- ability to gather, organise, and connect various sources of information related to the task

- ability to think laterally (I'll talk elsewhere about why I think this is a skill, not a 'talent')

- ability to stay on task, and not be drawn down too many rabbit holes

- curiosity and patience; lots of both

The ability to stay on task is harder than you might think, and takes some practice. How many times have you had the experience of looking up something that should take you five minutes at most, then spent hours watching YouTube videos on completely unrelated subjects? It can't just be me, surely.

> [!WARNING]
> **Spoilers ahead!** 
>
> This should probably go without saying as you're reading a walkthrough, but the rest of this article contains spoilers. If you'd rather have a crack at the puzzles yourself before reading this, you should [check out the repo yourself](https://github.com/seintpl/osintquiz).

---

### Getting to the start line

So what have we got, then?

Initially, we have a password-protected ZIP file (_rabbit.zip_), which we're told contains an archive of puzzles. The Seint tells us that progression at every stage is by providing an MD5 hash. This is not unusual in OSINT puzzles: each stage of @Sector035's puzzles is completed by sending a correct hash to a specific email address. I like to use [CyberChef](https://gchq.github.io/CyberChef/#recipe=MD5()) for hashing, as it includes lots of other useful conversion tools. 

> [!TIP]
> **File Hygiene**
>
> Just be careful with ZIP files downloaded from the internet. Hopefully you don't need telling to virus check archives and their contents. (Not suggesting there's anything wrong with The Seint's files, but it's a good habit to get into.)

Our first clue, then is:

`To start, just use the hash of the word "rabbit" (without quotes) to uncover the first level task.`

And as you might guess, you're prompted for a password to extract the ZIP:

![seint-ctf-2021-01-01](https://github.com/user-attachments/assets/265050af-0eaf-4e42-a7c1-e73447f3f91c)

Putting our clue to good use, we create an MD5 hash on the word 'rabbit' and use that as a password, Success, we're in!
Note: Hashing is case sensitive; the hash of 'rabbit', 'Rabbit', and 'RABBIT' are all different.

---

### STEP 1 - Photo geolocation and a walk in Google Maps

Unzipping Step 1 gives us five files, including a second ZIP (step2.zip). The remaining files include an image, and some text files:

``` text
step1.jpg
step1.text
step1 - hint.txt
step1 - hint 2.txt
```

Let's see if we can do without the hints... Here's the image:

![seint-ctf-2021-01-02](https://github.com/user-attachments/assets/5e478b96-e497-4d74-a91f-a78aca69c6e7)


