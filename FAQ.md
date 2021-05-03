# FAQ

### Where can I start?

Look for `intro`, `welcoming`, and `good_first_challenge` tags.

### Those are easy, what next?

Look for the point value. Quals challenges with low point values were solved by many teams -- you could be next :)

Challenges tagged `hinted` are also great to explore. Admittedly we don't have many right now, but suggesting some is a great way to contribute.

Note that the `easy` tag is carried over from the competition difficulty (which is hard in general).

### Everything is impossible!

The DEF CON CTF is akin to the Olympics -- things are supposed to be hard. Don't get discouraged though, we're gradually adding hints and links to write-ups, as well as making more challenges' server-side playable.

### No, really, this challenge is impossible to solve here

Our testing is not super-reliable, and it's possible that the new deployment doesn't work correctly. If you're confident that's the case, please [open an issue in this repo](https://github.com/o-o-overflow/archiveooo/issues) (or in the challenge's source repo) and we'll look into it.

In the meantime, consider re-building and running locally. Most binaries can be run outside docker without issues: in fact, many challenges were designed to be solved offline and required interaction just to get the final flag.

### Everything is super easy!

We're glad you think so... congrats! 🥇 

Could this have to do with the fact that this is an _archive_ of past challenges, many of which have public write-ups, source code, and flags? If so... that's not a bug -- the site is here to practice, people cheating by copy-pasting flags are only deluding themselves :)

On a more serious note, we do recognize that top teams probably don't need hints or to see the same challenges again: this effort is more dedicated to long-term archival and accessibility to non-top players. We still hope you will find it useful for occasional practice, and if you have suggestions we would be glad to hear them.

### Where can I report issues or suggest hints, achievements, features, etc.?

We hope you'll enjoy our archiving effort, and if you run into issues or have suggestions do contact us, either by [opening an issue here](https://github.com/o-o-overflow/archiveooo/issues) or via email.

Hints and extra notes for challenges are explicitly allowed (and encouraged!) -- the challenge author might have to confirm though.

We're also somewhat available on [DEF CON's discord](https://discord.gg/defcon) (CTF area).

Just keep in mind that preparing and running the competition is hard, and has priority over the archive.

### Can I get credit for suggesting hints?

We're open to adding a gray "suggested by" link next to contributions. No legal promises though.

### I want my VMs to stay up longer

Remember that this is a volunteer effort... the Order can provide only so much.

When possible we provided the pre-built container and/or the source code, so you can play on your laptop with decent isolation.

Also: **none of the challenges require extensive bruteforcing** -- in fact, during live competitions there were proof-of-work requirements specifically to prevent this (and overloading servers on purpose).

### What if I click "Spawn server" on all challenges?

We hope you will be kind enough to consider the spirit and limitations of what we're doing.

We want to make play as accessible as possible, if people start abusing it we may have to restrict this and we hope we don't have to.

## Archive code

### I love the auto VM spawning. Can I use it to host a CTF? Archive my own challenges?

The code is mostly geared towards archiving and long-term playing, but we'd love to expand to archiving more challenges!

Edges are a bit rough (right now we assume dockerization), but if you ran a top CTF and want to try archiving please email us.

### Can I run this myself?

It should be possible (it's simply a Django app + utilities, after all), but admittedly right now this is not tested beyond our test and production deployments.

Do feel free to open issues if you find bugs or have improvement ideas though.

## Philosophical matters

### What is the Order of the Overflow, and who do they think they are anyway?

Great question -- we have a full [philosophy page](https://oooverflow.io/philosophy.html) on this topic :)

### Is source code available for all challenges?

Source code is available for the majority of challenges, but not for all.

One of the advantages of the archive is that we can provide playable portions even without the full source code.

### Are you going to archive all OOO challenges?

We'd love to, but realistically some challenges will not be playable online. This is generally true for custom deployments (think the iOS and Xbox challenges, but also web challenges that had special dedicated servers during the game).

### You run one of the toughest finals of the CTF world, and there was no money to win?!?

That's correct, there's no monetary prize. DEF CON provides eight black badges and leather jackets (more than any other contest) and that's quite the prize in our opinion -- but let’s face it, if you’re playing for the prize you're kinda looking at it from the wrong side.

Like the Paul’s Street boys, we fight in a playground and we give it all… and we do it for the sake of the playground itself. Like the Paul Street lot, maybe one day this will become corporate ground and there will be catered lunches, paid flights, and millions of dollars to win. It wouldn't necessarily be a bad thing, we don't have much money and there are things that simply require it.

In the meantime, enjoy that our epic fights are still mainly fought (and organized!) by volunteers.

Fight for the common ground (our common ground), and find a community there.


### Who certifies that you’re actually important in the CTF world?

No one, really.

Well, DEF CON sort of does -- in the sense that this is an official event, it's been running continuously since 1996, and awarded more black badges than any other contest. Arguably, the first CTF community also intersected a lot with the DEF CON crowd (at least in the US), and so they were among the first to run a serious live attack-defense contest.

With that said, ultimately it's about what the CTF community feels. The DEF CON CTF is generally recognized as the “Olympics”, and organizer teams strive to realize that. This includes making very hard challenges, trying to fight team-size inflation, and being as transparent as possible with the scoring and game structure.

We recognize that there are extremely skilled hackers that just don't play CTFs or who play but (for example) only go to CCC. That's OK! With that said, we do try to reach out -- that's why many of our prequalifier events are based outside the US.


### I'm sold, but these challenges are still too hard.

Members of the Order also work on teaching challenges:
* [pwn.college](https://pwn.college), from our ASU members
* [MOBISEC challenges](https://mobisec.reyammer.io/challs), from Reyammer
* [how2heap](https://github.com/shellphish/how2heap), with Shellphish
* The list of playable [wargame sites](https://github.com/zardus/wargame-nexus) maintained by zardus

A great introductory CTF game is [PicoCTF](https://picoctf.com/).