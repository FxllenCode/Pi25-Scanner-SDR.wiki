# Step 0: Research, Planning, and Resources

Before we dive in, it is important to start with the most basic of basics on creating this project. There are many steps, and it is important to understand the project as a whole before diving in. This project is a combination of software and hardware, and it is important to understand both. 

If you want to get going right away, follow the table of contents of this page to begin research. If you want a better understanding of what you are doing, you can read below:

<details> 
<summary> Explanation </summary>



**What is Software Defined Radio? (SDR)**

Software Defined Radio is a radio communication system where components that have been traditionally implemented in hardware (e.g. mixers, filters, amplifiers, modulators/demodulators, detectors, etc.) are instead implemented by means of software on a personal computer or embedded system. While the concept of SDR is not new, the rapidly evolving capabilities of digital electronics render practical many processes which used to be only theoretically possible.

**What is Project 25 (P25) and Digital Radio Trunking?**

Digital Radio Trunking is a communication system that allows multiple users to share a set of frequencies efficiently. It is commonly used by public safety agencies, such as police and fire departments, to enable seamless communication between different teams and agencies.

In a Digital Radio Trunking system, a central controller manages the allocation of frequencies and resources. Users are assigned talkgroups, which are virtual channels that allow them to communicate with specific groups of users. The central controller coordinates the allocation of these talkgroups, ensuring that users can communicate without interference.

Project 25 (P25) is a suite of standards developed by the Telecommunications Industry Association (TIA) for digital radio communications. P25 trunking is a specific implementation of Digital Radio Trunking that adheres to the P25 standards.

P25 trunking systems provide enhanced features and interoperability between different manufacturers' equipment. They support advanced encryption, allowing secure communication between authorized users. P25 trunking systems also offer features like emergency call prioritization, group calls, and individual calls.

By implementing P25 trunking, public safety agencies can ensure reliable and efficient communication during critical situations. It enables seamless interoperability between different agencies, allowing them to coordinate their efforts effectively.

<hr>

Okay, at this point you probably have more questions and not a very good understanding of how digital radio systems *actually* work. I get it, I was there too. Let's break it down a bit more. 

While this project has "scanner" in the name, it is a little misleading. This is more effective than a scanner, and here's why:

Tradtional Scanners work by doing what they say: **scanning**. They scan through a range of frequencies, stopping when they hear a signal. This is great for listening to a few frequencies, but it becomes more complicated when you want to listen to more frequencies, or in our case, a trunked system. 

Here's a silly little graphic to help understand what a traditional scanner does. Here we have 3 frequencies, 123.0, 123.4, and 123.8:

<pre>
123.0 [OOOOOOOOOOOOOOOOOOOOOOO]
123.4 [OOOOOOOOOOOOOOOOOOOOOOO]
123.8 [OOOOOOOOOOOOOOOOOOOOOOO]
</pre>

In this case, the white Os indicate nothing being transmitted on the channel, and a red O would indicate a signal. The scanner would iterate through all frequencies, 3 in this case, by going through down the list, and then over to the right and back to the top when it reaches the bottom. Think `for` loops. Let's add some signals:

<pre>
123.0 [OOOOOO<span style="color:red">OOOOOOOOOOOO</span>OOOOO]
123.4 [OOOOOOOOOOO<span style="color:red">OOOOOOOOOOOO</span>]
123.8 [<span style="color:red">OOO</span>OOOOOOOOOOOOOOOOOOOO]
</pre>

So as explained earlier, the scanner will essentially (it's more complicated than this, this is a major simplifaction) loop through the frequencies. Here is what that looks like if we start from the first O in each of them, and "listening" is indicated by the frequency in yellow. The current place the scanner is at in indicated by a green line.

<pre>
123.0 [OOOOOO<span style="color:red">OOOOOOOOOOOO</span>OOOOO]
123.4 [OOOOOOOOOOO<span style="color:red">OOOOOOOOOOOO</span>]
<span style="color:yellow">123.8 </span>[<span style="color:red"><span style="color:green">|</span>OOO</span>OOOOOOOOOOOOOOOOOOO]
</pre>

Since the first signal heard was on 123.8, the scanner will stay on that frequency until the signal is gone, and then continue scanning. Once it stops hearing anything on 123.8, it will continue scanning, and nothing will be active again. 

<pre>
123.0 [OOOOOO<span style="color:red">OOOOOOOOOOOO</span>OOOOO]
123.4 [OOOOOOOOOOO<span style="color:red">OOOOOOOOOOOO</span>]
123.8 [<span style="color:red">OOO</span><span style="color:green">|</span>OOOOOOOOOOOOOOOOOOO]
</pre>

Once it gets to the next signal, it will stop again, and listen on that frequency.

<pre>
<span style="color:yellow">123.0</span> [OOOOOO<span style="color:green">|</span><span style="color:red">OOOOOOOOOOOO</span>OOOO]
123.4 [OOOOOOOOOOO<span style="color:red">OOOOOOOOOOOO</span>]
123.8 [<span style="color:red">OOO</span>OOOOOOOOOOOOOOOOOOOO]
</pre>

Now we begin to see a problem. There is an overlap, with a signal transmitting on 123.4 while there is still a signal on 123.0. The scanner will remain on 123.0 until the signal is gone, and then move to 123.4. This is a problem, because the scanner is missing the first part signal on 123.4. It will still listen to the signal once the first signal is finished, but it is missing parts, which could include important context.

<pre>
123.0 [OOOOOO<span style="color:red">OOOOOOOOOOOO</span>OOOOO]
<span style="color:yellow">123.4 </span>[OOOOOOOOOO<span style="color:red">OOOOOOO<span style="color:green">|</span>OOOOO</span>]
123.8 [<span style="color:red">OOO</span>OOOOOOOOOOOOOOOOOOOO]
</pre>

There are two main differences between a traditional scanner and a digital radio system. The first is that the scanner is not scanning through frequencies, but rather listening to a control channel. The control channel is a frequency that is always transmitting, and is used to coordinate the other frequencies. The control channel will tell the scanner what frequency to listen to, and when to switch. This means that it is not neccesarily scanning, but instead receiving information on where to listen to. These frequencies are automatically assigned by the control channel, and the digital scanner will listen to them. The SDR also allows for a larger range of frequencies to be listened to, and can be used to listen to multiple frequencies at once. Some Digital systems even allow for 2 entirely different conversations to be listened to on the same frequency. 

These conversations are split into "talkgroups", which are essentially channels. The control channel will tell the scanner what talkgroup to listen to, and the scanner will listen to that talkgroup. 

Here is a similar visualization of how a digital system works. The frequency 123.0 is the control channel, and the other frequencies are the voice channels.

<pre>
<span style="color:yellow">123.0c</span> [<span style="color:red">OOOOOOOOOOOOOOOOOOOOOOO</span>]
123.4  [OOOO<span style="color:red">OOOOOOOOOOO</span>OOOOOOOO] 
123.8  [OOOOOOO<span style="color:red">OOOOOOOOOOO</span>OOOOO] 

</pre>

As it listens to the control channel, it will receive information on what frequency to listen to. It will also include other data, such as the talkgroup, and sometimes the unit. This means that with the right amount of SDR dongles and the correct configuration, you can listen to an entire system without missing a beat.

</details>

## Research

Before purchasing and setting up equipment, it's probably a good idea to ensure that what you plan to accomplish is even possible. To start, think of the agencies you want to listen to. Think local first, and then slowly expand out. 

For the entirety of this project, I am going to use the hypthetical that I primarly want to listen activities in Raleigh, North Carolina. The best way of investigating if this is possible is to use Radio Reference's Database. 

Radio Reference's Database is run entirely by local volunteers who have set up their own scanners just like this one (and once you set yours up, you can contribute, too!). They have a great tool for searching. 

Let's start by going to [Radio Reference's Database](https://www.radioreference.com/db/browse/):

https://www.radioreference.com/db/browse/

![Map of the United States with colors](https://github.com/FxllenCode/Pi25-Scanner-SDR/blob/main/images/firefox_9dMPT0Mu1v.png)

On this page, we can see a map of the United States. Click the state you are interested in:

![Map of North Carolina with colors](https://github.com/FxllenCode/Pi25-Scanner-SDR/blob/main/images/firefox_cAGQJy12z4.png)

Then, choose the county you are interested in:

![Map of North Carolina with Wake County Highlighted](https://github.com/FxllenCode/Pi25-Scanner-SDR/blob/main/images/firefox_rePEfY5Q9B.png)

Once you are on this page, you can scroll down to view known frequencies for that county. However, in this case, we are more interested in the difference Trunked Systems in the area. Under the Entity table, click on "Trunk Systems" for your county. Note that the highlighted systems are ones that were just recently updated - but does not necessarily mean the intended system. 

![Map of North Carolina with Wake County Highlighted](https://github.com/FxllenCode/Pi25-Scanner-SDR/blob/main/images/firefox_RmLeiadWDw.png)

This page shows all of the nearby trunked systems. You may need to click through all of them to find the ones that include your agencies that you wish to listen to. In this example, we are going to be interested in listening to two systems, the [Cary/Wake P25](https://www.radioreference.com/db/sid/7976) system and [North Carolina VIPER](https://www.radioreference.com/db/sid/7118) system. 

Start with your primary system of intrest. In this case, we are going to start with the Cary/Wake P25 system. Look under the "Sities and Frequencies" section:

![Sites and Frequencies for Cary/Wake P25](https://github.com/FxllenCode/Pi25-Scanner-SDR/blob/main/images/firefox_1uaOQVhhGU.png)