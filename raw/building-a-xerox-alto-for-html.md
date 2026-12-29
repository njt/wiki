---
url: https://uniquehazards.com/2026/12/27/building-a-xerox-alto-for.html
date_fetched: 2026-12-29
---

*Or, How I Lost My Mind And Built a Personal AI Supercomputer, And How You Can, Too.*

Alan Kay has some banger quotes to his name. One of the best, IMO: “People who are really serious about software should make their own hardware.”

In 1973, Xerox PARC was gearing up to build, oh, you know, the foundations of modern computing. In relatively short order, the team on Coyote Hill Road would pioneer the graphical user interface, Ethernet, object-oriented programing, and laser printing, just to name a few of their insane contributions.

There was just one small problem: to do all this, they needed a computer that did not yet exist. Machines of the era lacked the processing power, memory, networking, bitmapped displays, and general flexibility that would be required. It’s fair to say the folks at PARC met the criteria of “really serious about software,” so their solution was to build the Xerox Alto, a custom-designed beast of a personal computer with specs at least a decade ahead of its time. Each one was hand-built and cost around $14,000 (an eye-watering $100K in today’s dollars). It was wildly impractical, but practicality wasn’t the point. It wasn’t a product; it was a time machine that enabled the team to live in a future where Moore’s Law would make this technology commonplace.

## We need a new time machine

Roughly fifty years later, we’re at a similar moment. LLMs and agents have fundamentally changed what computers can do and what our relationship to them can be. A computer that understands human intent and responds to human language is no longer limited by many of the assumptions that have underpinned computing for much of its history.

LLMs, code generation tools, agent harnesses, generative interfaces, and agentic memory systems are the raw materials from which a new kind of computer is about to be forged. It will be personal in a way that personal computers have never *actually* been, because it will be able to learn about us as users and adapt to our needs. The notion of pre-built applications will fade away in the face of on-demand, infinitely customizable software and interfaces. And maybe, just maybe, we’ll find that we’re finally ready to move beyond the good old desktop metaphor.

I’ve been convinced that this change is coming for a while now. It’s why I co-founded Telepath. And we’re far from the only people who see this coming. Many people are already exploring this opportunity space. But most of them are building their new computers on top of cloud-hosted frontier models and other cloud services. This is a self-defeating shortcut. It allows you to farm out all the hardware concerns but leaves you with a machine that isn’t really *yours*. A computer running a cloud model is like a computer with a CPU that Intel can reprogram or nerf at any time. To paraphrase my friend and Mozilla CTO Raffi Krikorian, you’re renting your computer instead of owning it. I’m not at all anti cloud models; our team uses them all the time, and picking hosted open weight models over closed frontier models does address some of the risk. But if your next computer requires a cloud in order to boot, we’re cooked.

There’s also a mindset impact at play here. As long as you’re paying per token you’re basically using an analog film camera. You find yourself counting every snap, thinking twice before clicking the shutter, conserving your options. Running models locally is like switching to a digital camera: all that hesitance melts away. You stop thinking about the tool, and you just *use it*.

The problem is that today’s personal computers aren’t architected for this new AI era. Most of them are short on inference horsepower, and most lack - often by orders of magnitude! - the VRAM required to run the most powerful models. To realize the true potential of the next personal computer, we need to skip past the current constraints of consumer hardware, past the GPU shortage, past the RAMpocalypse. We need to build a computer that can *locally* run the most powerful models available today, but on the user’s terms, and under their control. Only then can we freely explore and invent the future.

You know where this is going.

## Meet my Alto

Behold. I call this crazy thing the **Telepath Alto**.

I somewhat boldly invoke the Alto’s name not because I think I’m a Chuck Thacker- or Butler Lampson-level hardware genius, hell no. I didn’t invent anything here; I just assembled a bunch of off-the-shelf components. I call it an Alto because it’s a time machine: a computer that is extreme today but will be commonplace in a few years. (And by a weird coincidence, it costs about as much as the Alto did in 1973!)

My Alto is housed in a portable 8U mini-rack, with top-mounted handles for transportation. At its heart are two NVIDIA DGX Sparks, each with 128 GB of unified memory. The Spark is a unique platform because of its ability to easily pool both memory and inference power across multiple devices. With a total of 256 GB of memory available for inference, the Alto can run today’s leading open frontier class models, including GLM, DeepSeek, Qwen, and Kimi, and it can run them pretty fast.

The Alto additionally includes a conventional Intel-based mini PC from Dell. This computer runs the open source Hermes agent harness and a generative UI called Television that my startup is working on. If the LLM is akin to the central processor, then the agent harness is the OS kernel and Television is the GUI.

Also inside the Alto is a 10-gigabit switch for tying all the boxes together, a KVM switch, and a small touchscreen for showing useful system stats like memory usage and temperature. Everything is cleanly and securely mounted via custom 3D-printed mounts (if you’ve got a big enough 3D printer you can make your own; I purchased mine pre-made on Etsy). Finally, I threw in a CB radio-style push-to-talk microphone for easy and stylish voice control without the awkwardness of wake words.

A few weeks ago I brought the Alto with me to MozFest in Barcelona. I found that it - or rather, the Sparks - needed special export paperwork! It was quite the ordeal: I had to completely disassemble the Alto, pack the Sparks in my carry-on so I could produce them for customs in both the U.S. and Spain, and then reassemble the whole thing in my hotel room.

Worth it. Demoing the Alto was a blast - check out the video, which has been going viral on YouTube for some reason. Also a blast? Seeing people wrestle in real time with the knowledge that they were seeing a frontier model run locally, completely under my control and at impressive speeds. I even unplugged the Ethernet cable at one point during the demo to drive home this fact.


## Build your own

I’d love to see more of these beasts in the world. So here’s a complete bill of materials for the Alto, including model numbers, prices, links, and notes:

| Item | Model / notes | Qty | Total | 
|---|---|---|---|
| NVIDIA DGX Spark | 128GB RAM, 4TB storage | 2 | $13,899.98 | 
| Dell Optiplex 7010 (refurbished) | Intel i5-13500T Raptor Lake CPU, 16GB RAM, 256GB SSD - you don’t need to buy this exact model of course, but get at least 16GB of RAM and a recent CPU with hyperthreading | 1 | $442.79 | 
| TRENDnet 5-port 10G switch | TEG-S750 | 1 | $229.99 | 
| Justlink 4-port 4K HDMI KVM switch | KVM4M4C | 1 | $39.99 | 
| DeskPi 6.91 inch 1U touchscreen | DP-0101 | 1 | $89.00 | 
| DeskPi RackMate T1 8U mini rack kit | 8U high, 10 inch-wide mini server rack | 1 | $119.99 | 
| Extra DeskPi RackMate 1U shelves | You’ll want 3 metal shelves, installed backwards, to provide additional support for the Sparks and the Dell; the rack kit includes one | 2 | $56.98 | 
| QSFP cable for the Sparks | 0.4m length | 1 | $99.99 | 
| TP-Link USB Bluetooth adapter | UB500 Plus | 1 | $19.99 | 
| 1U custom-printed logo panel | Strictly optional, but fun if you want to visibly “brand” or otherwise customize your rig | 1 | $20.00 | 
| 3D-printed rack mount: DGX Spark | 2 | $149.98 | |
| 3D-printed rack mount: Dell Optiplex | 1 | $27.99 | |
| 3D-printed rack mount: TRENDnet switch | 1 | $39.99 | |
| 3D-printed rack mount: Justlink KVM | 1 | $39.99 | |
| USB push-to-talk CB-style microphone | I know it looks like a gimmick, but I swear it’s a blast to use. | 1 | $45.99 | 
| Total | $15,323 | 

Note that you’ll need some cables, too. I’ve included the funky DGX Spark interconnect cable, but beyond that you will need Ethernet patch cables, plus USB and HDMI cables for the KVM.

## Livability

A major consideration in building the Alto was **noise**. This machine sits next to me on a desk, and it needs to be livable. My previous AI workstation was a dual 4090 rig in a big tower case, with eight case fans plus to two fans on each GPU card. It sounded like a jet engine under load, and even at idle it was distracting, not to mention the heat it pumped into the room.

The Sparks are a revelation in comparison. In everyday use they are *absolutely silent*. I can’t even tell they’re on without holding my hand in front of the vents to feel the airflow. Only very rarely have I heard them make audible noise, and that was at full load in a warm room. Even then, it’s not very loud. The Dell is louder, although still nearly silent most of the time. This is a rig I can leave on all the time, which is of course the point.

## Software

As mentioned earlier, the Dell runs Ubuntu with Hermes as the agent. The memory system is from Plastic Labs, and the interface on top of it all is Television, our own product at Telepath. As configured for my demo at MozFest (seen in the video), it’s also running a pre-release version of Television with built-in voice in and out, using the text-to-speech and speech-to-text capabilities in Hermes. I can talk to it through the handheld CB radio, or a hacked Apple TV remote.

(I could have saved a little money and space by running the agent on one of the Sparks, but this is not The Way. You want every megabyte of unified memory in those Sparks to be reliably available for inference, and you want your agent to have access to its own dedicated memory and compute so that if it decides to spin up subagents or browser instances, nothing has to be compromised.)

The Sparks run DGX OS, a version of Linux that NVIDIA ships with them. I run a variety of models, but my current favorite is the recent DeepSeek V4.1 Flash 1214. I’ve also had great results with GLM 5.3 Flash and Qwen 3.8 Flash Next. All of these run across both Sparks at once.

The touchscreen is connected to the Dell over DisplayPort as a secondary display. It runs a little full-screen web app I vibecoded that connects to the Sparks and shows memory usage and GPU utilization. Tap it to show GPU and CPU temperature, and tap again for an animated idle screen that turns into a voice print when the machine is talking. It’s purely for information and aesthetics, but a dedicated touchscreen is useful in ways I’ve probably yet to explore.

To get models running, I’m using recipes from Mia’s AI Lab. They’re one of a number of people online creating custom recipes for getting specific models running on specific hardware quickly and easily. The recipes use either vLLM, which most people are familiar with, or one of the newer inference engines, specifically TensorFold, which seems to be on a tear lately. It feels like every week, optimizations drive up the output speeds of these engines. In the time I’ve owned the Alto (about two months) models have gotten faster without me changing the hardware at all. I expect that to continue for some time. There’s probably a lot of dry powder left in inference optimization.

## Alternative (and cheaper) builds

Look, I know $15K is a lot of money, even for a time machine. Fortunately there are other ways to build an Alto.

### One Spark instead of two

With a single DGX Spark you get 128 GB of RAM instead of 256, which is still an enormous amount of memory. You still can run very powerful models on it, like the new Qwen 4 35B, and still do a lot with a computer built around that.

### AMD Strix Halo

Outside the NVIDIA ecosystem, AMD has its Strix Halo platform. The AMD Strix Halo Developer Platform, as it’s called, is an *extremely* capable machine. I know because I bought one while building the Alto and used it for some time. It has 128 GB of RAM and is broadly comparable to the DGX Spark. The primary difference is that AMD’s ecosystem is not as mature as NVIDIA’s.

That said, the community has been stepping up. Over the last few months, support for Strix Halo has advanced considerably. There are now multiple inference solutions built for the platform that increasingly deliver competitive performance, and prefill speeds in particular have improved a lot. You can get Strix Halo with Windows or Linux. I highly recommend Linux for any serious work. Either way it comes with a lot of goodies: basically all the software is pre-installed and set up. I was running models within minutes of turning it on. It’s a very impressive little machine.

The main downside of Strix Halo compared to the DGX Spark is that it can’t interconnect and chain boxes the way the Spark can, and that’s a key part of how my Alto is so powerful. Because the Sparks can pool their memory, the model sees them as one larger machine. You can’t do that as easily or as effectively with AMD.

The main upside? It’s nearly *half the price* of the DGX Spark.

### Apple Silicon

A third option is the Mac ecosystem. You can now buy Mac Studios with 128, 256, or even 512 GB of unified memory. On paper they look quite similar to a DGX Spark, and Apple has shown that Thunderbolt can interconnect them in a similar way. You typically pay a premium for Apple products, but here not nearly as much as you used to. When I was building the Alto, I bought my first Spark for around $5,000. Two weeks later the price had jumped by another $2,000! So in theory I could probably get a Mac Studio with comparable specs for the same money or less, and not have to build anything. It’s compelling, I admit.

I still think NVIDIA has advantages over the other ecosystems, Apple’s included. Apple Silicon tends to struggle with prefill speed, although I expect that to improve over time, and software support is simply better across the board on Linux with NVIDIA than on macOS with Apple Silicon. But it’s a solid choice. My interest is in building a new kind of computer, though, and being restricted by Apple’s otherwise wonderful ecosystem and operating system makes that task a little harder.

### Less memory, less money

Finally, you can still do quite a bit with less. With just 24 or 32 GB of video RAM (like from a dedicated 3090/4090/5090 GPU card) you can still run very capable models. And if you’re willing to use cloud-hosted models, even the humble Raspberry Pi can be an option. A Pi Model 5 has enough compute and memory to run an agent perfectly well. Pair it with an open model hosted by someone like Fireworks, and you’ve made some compromises but also saved enough money to get yourself in the game.

## More info

My co-founder Rupert Manfredi and I gave a whole talk at MozFest about all of this: the computer of the future, the role that open source and local inference has to play, and the various hardware builds you can consider. We’ve also assembled a GitHub repo with a bunch of helpful links and references.
