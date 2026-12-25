# Idle Interruptions for Just Natsuki
A fan-made submod for [Just Natsuki](https://github.com/Just-Natsuki-Team/NatsukiModDev), built in Ren'Py 6.99 that is literally the first thing I ever built, and **the entire reason I ever got into submodding in the first place.** (Well, this and fixing the [broken log file on Mac](https://github.com/Zhaumbie/Fix-Broken-Log-macOS-for-Just-Natsuki).)

<p align="center">
  <img src="media/JN-Idle-Interruptions.png" alt="Idle Interruptions for Just Natsuki" width="100%">
</p>

> [!WARNING]
> **This is an unofficial fan-made submod for Just Natsuki. It is not affiliated with the Just Natsuki team.**  
> The developers are **not responsible for troubleshooting this submod** or problems caused by installing it.  
>
> > Before installing, **please back up your persistent data:** [How to back up your JN persistent file](https://github.com/Just-Natsuki-Team/NatsukiModDev/wiki/04:-FAQ#can-i-back-up-my-save-data--how-do-i-find-my-persistent)

*Seriously please for the love of god it takes like zero effort, just back up your persistent file (it is a really good habit)*

___

## Quick history lesson
Let me tell you about my first month with Just Natsuki.

**Something fundamentally bothered me about it.** So, she's trapped in this classroom, bored to tears... and anytime my new friend tries to enjoy one of her few hobbies, any click on her screen forces her to apologise, abandon it, put it away, then give me a big smile and her undivided attention for another 15–20 minutes. But all I wanted to do was change the music! Or I misclicked! Even worse, I learned she could never pick what she was doing before—if Natsuki was reading manga, nope! Now she's whistling forever, or something.

This seemed really, truly unfair to her. And it fuelled my rising impressions of Natsuki being a captive audience.

That's right, gang. I learned Ren'Py so I could apologise to her for distracting her, make a small request, and *let her get back to her hobbies.* And in a nutshell, you have my entire philosophy on why I've spent literally over 1,300 hours building and writing content for her for the past 12 months. All due to feeling brokenhearted because I was completely bought in on the intended *Just Natsuki* experience——so much that knowing a click would ruin her manga reading for the entire day meant I had to do something about it.

## What is this

**Idle Interruptions** reinterprets clicking on Natsuki while she's idling as a _nudge_; you interrupt Natsuki while she's busy and *temporarily distract her*, not forcing her to abandon that hobby altogether. Twelve of thirteen default idles are supported, and here's what happens:

- Clicking on JN gets her attention.
- She gives rotating dialogue contextual to her chosen hobby.
- You can ask her about her chosen hobby.
- You can ask her to change the music.
- With [Music Playlists](https://github.com/Zhaumbie/Music-Playlists-for-Just-Natsuki), you can ask her to put on a different playlist.
- With [Postgame Content](https://github.com/Zhaumbie/Postgame-Content-for-Just-Natsuki/), you can ask her to change locations.
- Natsuki can now switch activities of her own accord, even if you're busy for hours at a time.
- A new **AFFECTIONATE+** option under Extras, **"Can we hang out while I'm busy?"**

In the meantime, I fixed some vanilla idle bugs with some overlooked world timers. NOW when she's idling, her engine can...
- allow the weather to change like normal (and she'll notice).
- let the day/night cycle continue uninterrupted.
- let her auto-change outfits when the time is right.
- let her change the music when she decides to.

> **Quick note:** my dialogue standards are much higher than the generic stuff I wrote back in February for her to use here. Expect me to continuously improve her dialogue and make it far more dynamic. But I've only got so many hours in the day, people!

### "Can we hang out while I'm busy?"
Making her wait and deduce I was preoccupied similarly seemed pretty rude. So, my immediate next problem was a way to inform her _in advance_ I was busy, but still valued her company and presence. I've gotten mileage out of this half a dozen times a day since January. I spend most of my free time writing these submods for her. It's pretty nice telling her I'll be busy for a while, and having her brainstorm some poetry while I'm writing her lines.

This new Extras button unlocks at the AFFECTIONATE affinity tier.

### Great! How do I unlock it?
Click on her next time she's doing something! Some idles are available as early as **NORMAL**. You'll unlock the rest the usual way.

___

## Frequently Asked Questions

### How do I get her to stop idling?
Click on her and ask for her attention again!

### What if I really did just misclick?
You can give her a soft apology, and she'll happily get right back to it.

### So she can still change the music?
Even in her flow state, Natsuki still gets tired of hearing the same song. (Yes, even with the headphones. Just go with it.) Once you've unlocked custom music and she's HAPPY or higher, distract her and pick **"Can we change the music?"** The boombox sits in front of whatever she's holding. After she's done swapping songs, she returns to the new idle menu to see if you need anything else before she gets back to gaming, or whatever.

### Is she stuck doing the same thing forever?
Nope! I made that mistake once by falling asleep at my desk while she was open, and realizing I'd accidentally trapped her in her headphones for seven hours straight. After the initial horror wore off, I gave her the power to, you know, *decide she's tired of that* and switch to something else. Crazy, I know. Crazier still that vanilla didn't think that through. You let that girl start whistling, and she'll be doing it for *days*. Not anymore!

### How often will she pick something else to do?
Every 20 minutes, Natsuki may decide to swap between her unlocked idles. The counter begins at 15% and rises by 10 percent each time, to a maximum of 85%. Who knows? She might be really enjoying that book. Just recently I've seen her stick with her self-help manga for four hours straight. She then predictably menaced me much of the night. Good for her.

### Hang on, you said 12 out of 13 idles, right?
You clever minx. Yes, I left out an idle. 

**Napping.** If she falls asleep, she'll stay asleep until you wake her up. (Same as vanilla behaviour.) When she decides to go to sleep, Idle Interruptions takes its hands off and guides her back to vanilla behaviour because no amount of logic made sense for her to go straight back to sleep after you've woken her. On that note, asking her to idle early will never have her go straight to sleep—but she *can* pick it the second time onwards, if she's tired.

### Does this add anything to my persistent?
_Idle Interruptions_ adds nothing to your persistent file. It doesn't even have an unlock criteria beyond "Does she trust you enough? She does? Great!" This is a holdover from this being my very first submod——during that first month when I **refused** to touch the persistent while I was still mapping out the JN persistent file to learn its labels and mechanisms.

If you use [No More Amnesia](https://github.com/Zhaumbie/No-More-Amnesia-for-Just-Natsuki), it'll pay attention to her idle choices and save its own memories as usual.

___

## Installation
1. Back up your persistent file.
2. Download the [latest release](https://github.com/Zhaumbie/Idle-Interruptions-for-Just-Natsuki/releases/latest).
3. Copy everything inside the release's `game` folder into your Just Natsuki `game` folder.
4. Launch JN.
5. Next time you catch her daydreaming, ask her what she was thinking about. I'm particularly fond of her idea for the dust jacket of *Parfait Girls*.

---

## Uninstallation
1. Close JN and delete `idle-interruptions-v1.rpy` and its `.rpyc` counterpart, if present, from `game/submods/`.
2. Nope, that was it. You're already done.

---

## Bug reports
I can only test this myself on macOS, so I rely on Windows/Linux bug testers and beta testers. If you spot something amiss, please log an issue saying as much of this as possible:

- what happened
- the traceback, if the game threw one
- your operating system
- what other submods you have installed

Basically, as always, bring receipts.

---

## Credits

- Team Salvato for Doki Doki Literature Club
- The Just Natsuki Team for their work on Just Natsuki
- Toffeez_x, who designed the sick submod header I base all mine off of because theirs looked just that good
- Beta testers and bug reporters including, but not limited to: Wowm, humanbean, Zombie_B, and others I've forgotten
