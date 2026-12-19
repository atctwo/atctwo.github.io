---
layout: page
permalink: /projects/sipstack
title: sipstack!
enable_comments: true
author: "atctwo"
description: Portable VoIP-based telephone experiment cube
image: /projects/sipstack/sipstack-corner.JPG
thumbnail: /projects/sipstack/sipstack-corner.JPG
---

<style>
    .cool-figure {
        display: inline-flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        gap: 10px;
        width: 100%;
    }
    .cool-figure.flipper-screenshot img, video {
        width: unset;
        height: 120px;
        border: 10px solid #FE892B;
        /* border-radius: 0px; */
    }
    .cool-figure figcaption {
        font-size: 0.875em;
        color: var(--bs-secondary-color);
        text-align: center;
    }
    @media (min-width: 767px) {
        .cool-figure img:not(.smol), video {
            max-width: 70%;
        }
        .smol-container {
            width: 90%;
            display: flex;
            gap: 10px;
            justify-content: center;
        }
        .smol {
            width: 45%;
        }
    }

    .code-container {
        position: relative;
    }

    @media (min-width: 767px) {
        .btn-test {
            position: absolute;
            right: 0px;
        }
    }
    .btn-test button {
        padding: 0.375rem;
        font-size: small;
    }

    blockquote {
        padding: 10px 10px;
        border-left: 3px solid var(--bs-secondary-color);
        color: var(--bs-secondary-color);
    }
    blockquote > p {
        margin-bottom: 0px;
    }
    html[data-bs-theme="light"] .about-social-dark {
        display: none;
    }
    html[data-bs-theme="dark"] .about-social-light {
        display: none;
    }

    .sipstack-tbl {
        table-layout: fixed;
    }
    .sipstack-tbl-td-img {
        width: 35%;
    }
</style>

Recently I've been playing around with phones a lot!  This seems to be something that requires a lot of infrastructure (broadly, what do you plug the phones into?), so I put all of the answers to that question into a wee box so I can unplug the whole thing and put it away when not needed.

Despite being a by-product of a few other projects, it's kinda turned into a project in it's own right.  So I thought I would document it, in case anyone else is interested!

It (currently) contains a full SIP server for softphones, a DECT base station for cordless phones, and an ATA for use with analog phones.  If I make any changes to the stack I'll hopefully remember to update it here!

<figure class="cool-figure">
    <img src="/projects/sipstack/sipstack-front.JPG" alt="Picture of the sipstack.  A 4U 10-inch server rack sits on a colourful desk mat with monitors in the background.  The front of the rack contains four panels - from top down: a blanking panel with sipstack!! written on it, a brush panel, a shelf with a hAP ac router and an HT801 ATA, and a Mac Mini mounted using a 3D printed enclosure.   on top of the rack sits a DECT base station.  to the left of the rack there's a docked Gigaset cordless phone">
</figure>

# Background
Telephony is something I had wanted to get into for a while, but after [EMFcamp 2026](https://www.emfcamp.org/) I really started gathering equipment and playing around with it.  In particular, I was able to obtain an Mitel RFP 35 DECT base station in a group buy.  I didn't really have any ideas of what to do with it, I kinda just wanted to have one in case I thought of a project for it.

In August 2026, I was asked if I wanted to help out running an RF hacking village at [BSides Belfast](https://bsidesbelfast.org/) in September.  We were brainstorming ideas of what RF security stuff to demonstrate, and I suggested showing DECT sniffing using an HackRF.  I had no idea if this was possible, but it turns out it was, and there was *some* existing software to do this.

I threw together a pile of equipment I had on hand to get the RFP up and running, and was able to get the demo working!  The demo went pretty well, and afterwards I was then invited to help run the village at [BSides London](https://bsides.london/) in December, to which I said yes.

I wanted to tidy up the demo before London because it really was just a pile of stuff I happened to have.  The DECT sniffing side of the demo was something I really wanted to improve on by making my own version of the software I found online - this continues to be a work in progress, but I'll be releasing that on its own when it's done!

To make the development of the software easier, as well as to make it easier to transport all the hardware to London, I decided to build the various components into one self-contained enclosure.  Eventually I settled on building everything into a single 4U 10-inch rack, because they are baby!!  (They are small and relatively lightweight, often have handles for portability, and use a standard modular mounting system).

This became a kind of project in it's own right, which I've been calling **sipstack**!  This page is intended to be an overview of the stack, it's components, and how they're all connected and mounted.  It will probably change over time, so hopefully I'll remember to keep this page up to date!

(The demo went really well at London, and some people seemed more interested in the SIP box than the DECT hacking demo :p)

# Hardware
<figure class="cool-figure">
    <img src="/projects/sipstack/sipstack.svg" alt="Diagram showing the different components of the sipstack and how they're connected (both in terms of data and power)">
</figure>

## Components
<table class="table sipstack-tbl" markdown=1>
<tr>
<td class="sipstack-tbl-td-img"><img class="sipstack-tbl-img" src="/projects/sipstack/hapac2.JPG" alt="a hAP ac router sitting on a wooden surface.  it's got a sticker stuck to it, showing a picture of a hAP ac router covered in heart emojis"></td>
<td markdown=1>

Each component talks to each other over a network, which is managed by my beloved [Mikrotik hAP ac](https://mikrotik.com/product/RB962UiGS-5HacT2HnT).  The router serves the following main functions:
- it acts as a switch to route IP traffic between all the other parts
- it runs a Wifi access point for external devices to connect to (eg: an old Android phone running a softphone SIP client)
- it also acts as a Wifi station, acting as a gateway to an upstream internet connection
- (although you can also just connect port `ether1` to a regular DHCP upstream)

</td>
</tr>

<tr>
<td class="sipstack-tbl-td-img"><img class="sipstack-tbl-img" src="/projects/sipstack/macmini.JPG" alt="a picture of a mac mini sitting on a colourful desk mat.  it's a square block of aluminium with the apple logo shown on top"></td>
<td markdown=1>

The main telephony component in the sipstack is the SIP server
- this runs on a [late 2014 Mac Mini](https://support.apple.com/en-us/111931).  there are probably better computers you could use for this (like a ThinkCenter or something) but it's what I had on hand
  - at some point a few years ago, I replaced the stock HDD with a 1TB SSD.  it's kinda annoying to take apart but it's definitely worth it for a boot drive!
  - I also configured it to automatically boot after a power failure, so that I wouldn't have to press the power button when I turned the stack on
    - macOS has had [a System Settings setting for this](https://support.apple.com/en-gb/125517) since 26.5, but that version is too new and won't run on this Mac.  so you have to do it from [the Terminal](https://williamlam.com/2013/02/enable-auto-startup-after-power-failure.html)
    - that was tricky since my Mac had Linux on it.  thankfully I was able to get a macOS terminal by booting into the Mac recovery image
- it's running Proxmox, so you could run other things on it like automated SIP clients.  but for now the only VM running on it is the PBX
- the PBX I'm using is [FS PBX](https://www.fspbx.com/); this is a FusionPBX fork which I'm using because it's (relatively) easy to use, and I have a few friends who use it
- (this is the piece of software that acts as the SIP server.  every single call is routed through here, and stuff like extensions and voicemail are all handled here)

</td>
</tr>

<tr>
<td class="sipstack-tbl-td-img"><img class="sipstack-tbl-img" src="/projects/sipstack/ht8012.JPG" alt="a small black box sitting on a wooden surface.  it has three ports (a blue RJ45, a green RJ11, and a black micro USB).  it has a little circular status LED section on top"></td>
<td markdown=1>

For connecting real analog phones, the sipstack has a [Grandstream HT801](https://www.grandstream.com/products/gateways-and-atas/analog-telephone-adaptors/product/ht801) Analog Telephone Adapter (ATA)
- this has a single FXS port (that is, an RJ11 port to which you can connect an analog telephone)
- at some point I'd like to upgrade to an [HT802](https://www.grandstream.com/products/gateways-and-atas/analog-telephone-adaptors/product/ht802) (which has two FXS ports, so two independent phones)
- or something like an [HT813](https://www.grandstream.com/products/gateways-and-atas/analog-telephone-adaptors/product/ht813), which has an FXO port (like an upstream, so you can connect the stack to a real phone network)

</td>
</tr>

<tr>
<td class="sipstack-tbl-td-img"><img class="sipstack-tbl-img" src="/projects/sipstack/rfp35.JPG" alt="an RFP sitting on a colourful deskmat.  it takes the form of a nondescript grey box with four LEDs on the top, which are annotated with an adhesive label.  three ports are visible on the side"></td>
<td markdown=1>

For connecting DECT phones, there is a Mitel RFP 35 IP
- this is the most interesting part to me as of late :3
- I got a hold of one as part of a group buy after EMF2026.  these models are often used by the Phone Operation Centers at EMF and CCC events
- because they are fairly industrial, the public documentation is sparse.  but because they're so commonly used at hacker events, there are huge amounts of *unofficial* documentation
  - setting up the RFP is a **pain** but as long as you follow a guide it's doable; I used [howto-dect](https://howto.dect.network/)
- in the sipstack, the RFP is configured to run the OMM on the RFP itself.  it would be possible to run the OMM in a VM on the Mac Mini, but that seemed more complicated than it needed to be given the sipstack only has a single cell

</td>
</tr>
</table>

## Power
The entire stack is powered from a single [Tecmojo 3-gang 10-inch PDU](https://tecmojo.co.uk/products/3-way-10-inch-rack-mount-pdu-13a) - this means the whole thing has a single power cord that can be plugged into any wall socket.  This PDU has a little power switch, so I can turn the entire stack on and off really easily!

<figure class="cool-figure">
    <img src="/projects/sipstack/pdu.JPG" alt="Picture of the sipstack.  A 1U 10-inch power strip sitting on a colourful desk mat.  there are three type G (UK) power sockets and a little rocker switch covered by a cover.  there's a single mains cable coming out of it, going offscreen, then coming back into the picture with a UK mains plug on the end">
</figure>

The hAP ac is powered with 48V via barrel jack from a power brick, meaning that port `ether5` can be used to supply slightly less than 48V to power the RFP via Power-over-Ethernet.  I had previously used a separate PoE injector to power the RFP, but running it off the hAP ac means that both devices can share a single socket on the PDU :)

The Mac Mini occupies the second mains socket on the PDU, being directly powered from 240V mains.  The ATA runs off a micro USB cable, which is connected to the Mac Mini for 5V power (but not any data).

## Construction and Mounting

<div style="width: 100%; display: flex; justify-content: center;">
<table class="table" style="max-width: 450px">
    <tr><th>slot</th><th>front</th><th>back</th></tr>
    <tr><td><em>top</em></td><td colspan=2>RFP 35</td></tr>
    <tr><td>4</td><td><em>blanking panel</em><br>with <code>sipstack!</code> lettering</td><td>PDU</td></tr>
    <tr><td>3</td><td><em>brush panel</em></td><td><em>brush panel</em></td></tr>
    <tr><td>2</td><td>hAP ac<br>HT801</td><td><em>blanking panel</em></td></tr>
    <tr><td>1</td><td colspan=2>Mac Mini</td></tr>
</table>
</div>
<br>

<table class="table sipstack-tbl" markdown=1>
<tr>

<td class="sipstack-tbl-td-img"><img class="sipstack-tbl-img" src="/projects/sipstack/rack.JPG" alt="a picture of the rack sitting on a colourful desk mat, with nothing mounted inside it.  it's just the rack ears, side panels, bottom bracket and top lid (and handles)"></td>
<td markdown=1>

The stack is built into a [Tecmojo 4U 10-inch rack](https://tecmojo.com/products/tecmojo-4u-network-rack-10-inch-mini-server-rack-with-2-side-translucent-panels-2-top-handles-7-87-inch-deep-for-10-inch-it-equipment-a-v-devices-white)
- it's 200mm deep, and has rack ears on both sides
- generally, the main components like the router and ATA are mounted onto one side while infrastructure components like the PDU are mounted to the other side
- both sides have one brush panel each, to allow cables to pass in and out of the inside of the cube
- unused slots have a blanking panel

</td>
</tr>
<tr>
<td class="sipstack-tbl-td-img"><img class="sipstack-tbl-img" src="/projects/sipstack/hapac-ht801.JPG" alt="the hAP ac and HT801 side-by-side in the shelf.  they are both surrounded on their sides by a hexagonal mesh wall, and the two components are held in by masking tape"></td>
<td markdown=1>

The hAP ac and HT801 are mounted into the same slot using [this parametric 10-inch shelf](https://makerworld.com/en/models/1795986-v2-1-1-parametric-10-inch-rack-shelf) by adonishi on MakerWorld
- the two devices are *just about* small enough that they can sit side-by-side in a single U.  however, the tolerances are pretty tight!
- I ran into an issue where the hexagonal structure of the tray for the hAP ac kept pressing into the reset button.  I at one point had it powered on for long enough that the pressed-in button (which I didn't realise was pressed) caused the router to do a factory reset :/
- my workaround to this was to take a pair of side cuts and carve a hole around the switch to prevent it being pressed :p
- the model is parametric so you can use it to make whatever shelf you want!  but for convenience [here is the STL for the version I printed](10inch-hapac-ata-v2-flat.stl)

</td>
</tr>

<tr>
<td class="sipstack-tbl-td-img">
    <img class="sipstack-tbl-img" src="/projects/sipstack/macmini-rack.JPG" alt="two 3D printed mounts.  they are 1U tall, have a cutout in the front panel to access the computer, and have a curved brackety thing to hold the Mac Mini around its circular base"><br><br>
    <img class="sipstack-tbl-img" src="/projects/sipstack/macmini-rack-installed.JPG" alt="the two mounts mounted in the rack, with the Mac Mini between them.  you can see the Mac's circular base caught between the two">
</td>
<td markdown=1>

The Mac Mini is also mounted using a pair of [3D printed mounts](https://www.printables.com/model/1092214-10-1u-rack-mount-for-mac-mini-2010-2023/related) by Neric on Printables
- i think you really only need one of these, but because the rack I was using was 200mm deep I was able to fit two of these *perfectly* side-by-side (front and back) with the Mac Mini wedged in between
- the Mac does have about 2cm of wiggle room, but that could easily be fixed with some tape.  For now I've worked around it by pushing the Mac to one side and filling the gaps on the other side with Blu Tack
- I did have to drill a hole in one of them, because the opening doesn't make it easy to press the power button


</td>
</tr>

<tr>
<td class="sipstack-tbl-td-img">
    <img class="sipstack-tbl-img" src="/projects/sipstack/rfp-sticky.JPG" alt="a view of the top lid of the rack.  it has two command strip halves in the centre"><br><br>
    <img class="sipstack-tbl-img" src="/projects/sipstack/rfp-sticky2.JPG" alt="the bottom of the RFP with two matching command strips in the center">
</td>
<td markdown=1>

The RFP 35 is attached to the top lid with command strips.  
- I wanted to have it mounted in a removable way for if I needed to flatpack the rack or take it apart
  - originally I wanted to install some mounting pegs using the holes in the rack's lid, but I didn't have anything on hand to make something like that.
- You have to be kinda careful when reattaching the RFP, because if you press down too hard it flexes the acrylic lid and feels a bit scary.

</td>
</tr>
</table>

<br><br>
<figure class="cool-figure">
    <img src="/projects/sipstack/teto.jpg" width="500px" alt="A side profile of the rack.  It imprisons a Kasane Teto plush, due to her Crimes.">
</figure>

Thanks for reading!!  Hopefully you found this useful or at least interesting, and let me know if you have any thoughts or questions!! 