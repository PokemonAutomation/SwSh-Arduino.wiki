# **WIKI UNDER CONSTRUCTION**

***

# Video Hardware:

The video capture hardware is separate from the device controller emulation. Therefore it's the same for all devices.

**Required Hardware:**

1. A video capture card. (**Choose one based on your needs**) 
   1. Capture Card w/o TV output (Budget buy) ([example](https://www.amazon.com/IPXOZO-Streaming-Teaching-Conference-Broadcasting/dp/B08YXJ9HSK/ref=sr_1_5?dchild=1&keywords=capture+card&nav_sdd=aps&pd_rd_r=e4547425-9858-48a7-b5f9-8fb75a0fbc3c&pd_rd_w=nUE8U&pd_rd_wg=KuMUY&pf_rd_p=04238f10-283f-4984-9ede-1a6d0468e860&pf_rd_r=AA4EQT5FNAJQ71VBW7CZ&qid=1624238705&refinements=p_36%3A1253503011&s=electronics&sr=1-5))
   > The cheapest ones can be less than $10. However, they have no TV output, are limited to USB 2.0 bandwidth, and may have video quality issues.
   2. Loop-Out Card (Good middle ground, but expensive) 
   > if you want a tolerable video quality you'll want one that uses USB 3.0.
   3. Pass-Through Card (If you want to live-stream) ([example](https://www.amazon.com/Mirabox-Passthrough-Nintendo-Streaming-Recording/dp/B08QJ84JNP/ref=sxin_11?asc_contentid=amzn1.osa.c86db50a-2dc4-48ab-83f5-b282f4579319.ATVPDKIKX0DER.en_US&asc_contenttype=article&ascsubtag=amzn1.osa.c86db50a-2dc4-48ab-83f5-b282f4579319.ATVPDKIKX0DER.en_US&creativeASIN=B08QJ84JNP&cv_ct_cx=capture+card&cv_ct_id=amzn1.osa.c86db50a-2dc4-48ab-83f5-b282f4579319.ATVPDKIKX0DER.en_US&cv_ct_pg=search&cv_ct_we=asin&cv_ct_wn=osp-single-source-earns-comm&dchild=1&keywords=capture+card&linkCode=oas&pd_rd_i=B08QJ84JNP&pd_rd_r=12fb6197-138d-45ab-ade7-4cb27336b989&pd_rd_w=yjrWv&pd_rd_wg=bKJt5&pf_rd_p=2a3243ce-188f-426b-9a7c-cd22d207971e&pf_rd_r=AA4EQT5FNAJQ71VBW7CZ&qid=1624238581&sr=1-3-64f3a41a-73ca-403a-923c-8152c45485fe&tag=gamerevolution-tca-20))
   > The more expensive ones can be over $100. These support TV output and use USB 3.0 or PCIe. These are meant for livestreaming.
   > If you want to display the video both on your TV and in your computer, you will need one with TV output with pass-through. Each of these will add to the cost.
2. HDMI cable(s)
   > Regardless of what capture card(s) you choose, you will need either 1 or 2 HDMI cables to connect them to your Switch and/or your TV.

Note: For the purposes of Pokémon automation, the cheapest capture cards appear to be sufficient. But if you want a tolerable video quality you'll want one that uses USB 3.0. And if you want to display the video both on your TV and in your computer, you will need one with TV output with pass-through. Each of these will add to the cost.

# Capture Card Type Explanations

### Capture card without TV output:

Display video only with your computer. (Price Range: $10 - $20 depending on USB 2.0 or 3.0)

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/capture-card-nopt.jpg" height="400">

### Capture card with TV output:

Display video both on TV and in your computer.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/capture-card-pt.jpg" height="400">

**Pass-Through vs. Loop-Out:**

Capture cards with both computer and TV output come in two flavors:
- Pass-Through (Price Range: > $40)
- Loop-Out (Price Range: > $25)

Pass-Through cards are generally more expensive, but they have the lowest latency from the console to the computer (even lower than the capture cards without TV output).

If you intend to do any serious gameplay from your computer, it is highly recommended to get a pass-through card even if you don't intend to display to a TV. Loop-out cards and cards without TV output have high enough latencies that it may be difficult to play on the computer.


## Software Setup

This step is optional since it isn't needed for Pokémon automation, but recommended anyway for everyone who has a video capture device.

Once you have your video hardware, download and install [OBS](https://obsproject.com/download). Learn how to use OBS, as it's the standard for streaming recording and will be useful for troubleshooting your hardware setup. Aside from streaming their gameplay, many users use OBS to record their shiny hunts to determine if a shiny is star or square before deciding whether to catch it or pass it up.

This guide will not go into detail on how to use OBS. There should be plenty of other online resources for that.

<img src="https://raw.githubusercontent.com/PokemonAutomation/SwSh-Arduino/master/Documentation/Tutorials/images/obs.png" height="600">