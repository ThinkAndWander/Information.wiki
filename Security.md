You probably won't be targeted directly by surveillance unless you're part of a resistance org, although the regime may add AI targeting. Censorship is more likely since it's easier to make companies like Google omit search results. The regime is focused on economic factors, not digital lockdown. You'll probably be fine if you just:
- use corp alternatives listed in [Information Directory](https://github.com/ThinkAndWander/Information/wiki/Information-Directory/#digital-alternatives)
- find and open security/privacy settings, turn off telemetry, etc. Guides are easy to find
- stop reusing passwords or biometrics
- use a VPN, if you feel like it then use VMs

**Security levels**  
If you still want security, this is where you should start:
- for extreme security, secure your environment and discuss only in person or secured radio
- for high security, use a closed-circuit connection between any number of prepared computers
- for moderate security, use a trusted, controlled computer following safety protocols
- for casual contexts, follow your normal browsing activity

## Physical security
**Managing your presence**  
This step occurs before you choose a level of security.

Reduce surveillance:
- dispose of voice listening devices, such as Amazon Home
- disconnect the smart dashboard features of the cars you drive
- curtain your windows so you can't be watched from outside
- physically disconnect or shutter cameras and microphones when not in use
- Get a P.O. box so when you provide physical addresses, it's not your house
- Wear a face mask in public, like you would in Covid

Distrust tech products of publicly-traded companies and corporations which may have microphones and cameras. This includes all listening appliances such as Amazon Home, and smart dashboards in cards. When microphones and camera hardware is not in use, keep it physically disconnected and shuttered so that it can't record even if it was somehow on.

Chances are you're not paranoid and you use insecure computers and phones, which is ok for casual use. Keep your casual internet, banking, and bills activity there. Only secure the activity that needs it. This keeps you inconspicuous. Do not use phones for anything serious.

While in public:
- wear a face mask to avoid contagion and face identification
- drive a private vehicle when possible for anonymity
- dress and act in an inconspicuous manner
- do not engage sensitive contacts or resources in monitored places
- prefer streets and locations with low camera presence

**Physical self-defense**  
Protect yourself regardless of the regime, up to at least non-gun weapons. If you can legally get a gun, do so. Take training. If not, consider self defense training and pepperspray, tasers, or a bullet-proof vest.

For your house, make hammers and knives available on short notice if needed. You can weaponize chemicals which is a domestic warfare topic beyond this guide, but there are resources out there. Read about possible improvised weapons, like frozen vegetable bags.

## Basic digital hygiene (car)
The best security is to use a car older than about 2009, and order parts to a friend or P.O. box to service yourself. Newer cars collect data through smart dashboards, and are susceptible to keyfob signal hijacking. If you must drive one with a smart dashboard:
- Don't register your car or any digital service on the dashboard
- Don't associate any device with the car via bluetooth, Android Auto, etc. If the car has a dedicated phone plug, you might want to use a USB charger via the cigarette jack instead

## Basic digital hygiene (computer)
This guide mixes secure habits with the digital normalcy you're used to, and is useful to interface with insecure sites like social media you log into, your employer's mandatory apps, etc. See [defensive checklist](https://defensivecomputingchecklist.com/) for assorted concerns

**Digital footprint**  
Everywhere you go you leave data such as logs of your public IP and login attempts, device info, etc.

- Reduce tracking
  - Get lots of cash from your bank and pay with that instead of, or alongside cards depending on when you need anonymity
  - Use tracking blockers and adblockers, Firefox still allows it (uBlock Origin)
  - Clear or prevent accumulation of cross-site cookies in your browser settings
  - Install apps directly instead of through app stores
  - Generate temp email addresses for account signup verification by visiting Proton mail, tempmail, or another service
- Use good passwords
  - Long, varied, symbols, numbers, mixed caps, not just known words/slang
  - Use unique passwords so if one site is breached, the data can't be used to try breaking into other sites you use
- Never sync data to a server or browser, especially passwords and sensitive data like a credit card or address
- Never sign in with biometrics like face, voice, eye, finger. It gets aggregated and sold illegally

**Operating system**  

Use a physical computer that has not been used, freshly wiped and reformatted, with a non-vendor version of a feature-stripped distribution of Linux installed as the only operating system. I recommend [Tails OS](https://tails.net/). Keep wireless connectivity offline until the computer is secure, and all information needed has been installed through a trusted USB or other device you control. All unnecessary apps should be removed to reduce tracing attacks and network activity should not be occurring passively. At this point, you may either:
- use this computer for secure internet access
- use this computer for wired LAN access with no wireless card physically present

The choice you make is mutually exclusive.

Note: some prefer Windows or Android OSes due to modernized security habits which Linux lacks. However, these come with the drawback of being closed-source products of corporations who support the regime. Therefore, you're faced with the danger of receiving malicious updates or the weaponization of existing structures in these OSes coupled with a conflicting need to stay up-to-date on security patches. As such I recommend temporary OS installations over all others, but there are hardening tools for Windows <sup>[[1]](https://github.com/AndyFul/Hard_Configurator)</sup> <sup>[[2]](https://www.oo-software.com/en/shutup10)</sup> that provide at least a little security on fresh, vendor-free installs.

**Browser**  
The less online it is, the better. Use anonymous browsers e.g. the TOR Browser or Mullvad, which are best. Vet the version you choose and if unsure, prefer older copies (but pay attention to security vulnerability patches). If using TOR, try to use .onion sites when available as they're safer. In all cases, the final website knows your public IP address (and therefore, region the computer is from) unless you use a VPN.  
[Browser guide](https://privacytests.org/)

Get a small, reliable VPN (virtual private network) service with no servers located in the United States. What a VPN does is take a request for data that you send, and request it for you; this also means it can read any unencrypted data that reaches it. The website you're trying to reach is therefore given information about the VPN server's location, which is often in different countries. This is a well-known loophole to get around censorship as well.  
[VPN guide](https://proprivacy.com/vpn/guides/who-owns-your-vpn)

Avoid visiting websites that like to aggressively scrape your data. It's probably a good idea to consider U.S. gov websites a similar risk, now. Avoid creating a "digital footprint", i.e. avoid logging in to places, or visiting different sites in one browser session. All of this can be used to track you.

When preparing software, it helps to make sure the listed file signatures match the file signature of the downloaded file before you run it. On Windows, you would open Command Prompt and enter something like `certutil -hashfile "C:\folder\subfolder\item.pdf" SHA512`, with the path of your file and the strategy (this one is SHA-512) associated to the online listing for the file signature. This helps you avoid viruses.

## Basic digital hygiene (phone)
Right now: delete the app `Android System SafetyCore`. It's from late January and has all permissions, will install regardless of SLA and is VERY likely spyware.

For a casual phone that has any privacy, buy a Pixel phone and replace the operating system with GrapheneOS using the web installer. Then use F-Droid as the app store instead of Google Play, and never link it to any services. You can install programs on it using debug bridge from your computer. Keep wi-fi off so it doesn't get associated to your phone details.

For something slightly more secure, have a friend who lives a small distance from you go out and use cash to buy a phone that's prepaid on the Mint Mobile network, then reset it to factory default on the phone and then again using a computer. Once it's wiped, turn off Bluetooth and Wi-Fi. When you're downtown or near your friend's house, use public Wi-Fi to buy data using gift cards, using a temp generated mail and a real but far away address. Use a hard-to-guess PIN, never biometrics. Now disable Wi-Fi again and leave it off forever. Especially do not use it at home. Use end-to-end encrypted apps on a VPN for all use. Keep your burner phone completely shut off until needed and only use it when needed. Once it's tied to an event of interest, you might as well throw it away.

No phone connection is anonymous to the government due to how SIM technology works, coupled with network data requests. There *are* anonymous protocols out there, but they're illegal in the USA because we like spying on ourselves. Your best bet is encrypting your voice and data before it gets sent through phone networks.

## Organized group security
Individuals rarely possess the resources to fight a regime on their own without being a well-known target. Groups are your friend, but it requires serious consideration.

Vetting recipients:
- follow need-to-know principles
- ideally, they should be known for some time and background-checked
- evaluate the conditions of how you met to ensure no ulterior motives
- identify their interest and ideal involvement

Communications:
- for digital communication, follow security guidance on this page
- create channels to separate levels of knowledge and members use different aliases on each level
- indicate when you arrive and leave from a non-secured location i.e. public

**Need to know basis**  
All group members should identify themselves only by an alias in communications, and a single individual should have a different alias for each channel of information they talk. If that alias may be compromised, strategize to start using a new one, and avoid activity that draws association to the old.

Telling members only what they need in order to function keeps operations secure. Change meeting locations, aliases, and passwords when there is any threat of identification. Multi-segment passwords where each person knows only part of it are best because it's resilient to interrogation and gives you time to rotate the password.

## Digital security (in depth)
**For a secure offline computer**  
- used for high security data
- all computers involved must have not been used before in any capacity
- surge-protected power, emergency power source is recommended
- trust in both hardware function and distributor's policies:
  - search distributor and your nation's history for related tampering / surveillance
  - peripherals are rotated only as needed and are also vetted
  - Intel and AMD chips provide physical circuit backdoors with shutdown contingencies if made inactive. Use open firmware manufacturers
- physically remove any network/wi-fi card and disconnect USB ports
- use a stripped, trustable, non-vendor version of command-line-only Linux
- all computers that store or handle data follow "offline data handling" strategy
- if multiple offline computers:
  - all are in the same closed-circuit LAN connection in secured environment
  - any connection requires manual session initiation and acceptance on both sides
  - consider different computers for long term vs. short term storage vs. transfer
  - use only RAM for transfer-only computers so they cannot store data by accident

**Offline data handling**  
- only create or access data when needed, and remove when provably unnecessary
- encrypt data using oldest PGP-based algorithm with no known concerns (it's more vetted)
- PGP private key is known only to a controlled hardware key where it is stored
- the secret can be spread across multiple keys to require all of them to decrypt, in which:
    - maintainer awareness of other maintainers can compromise need-to-know
    - maintainers and their keys do not cohabit, did not previously know each other, and have no conflicts of interest
    - a potentially compromised maintainer results in key rotation and a replacement maintainer
    - no part of the split key should be enough to guess or brute-force the rest of the key
    - this is best for long-term storage
- rotate the secret on semi-random intervals
- develop contingency protocols for data breach and corruption (backup restore, key rotation, data destruction, etc.)
- keep an unpowered backup and rotate storage and computer hardware bi-yearly
- anywhere a password is used:
    - no multi-factor authentication across devices with less security
- when destroying data:
    - if it's less than all data, overwrite all sectors with 0
    - if it's all data, overwrite with 0s and then physically destroy it
    - dispose of the destroyed pieces into different locations
- when rotating keys:
    - reformat all known data to use the latest keys only
    - do NOT allow data encrypted with old keys to leak
    - do NOT keep or inform what the old keys were
- pitfalls:
    - do not rely on tamper protection. Data redundancy avoids loss much better
    - do not substitute obfuscation in place of security
    - do not encrypt already-encrypted data. It creates exploitable artifacts that can reveal the key

**For a secure online computer**  
- used for low security
- not allowed to store, transfer, or view high security data
- not allowed to connect to any networks or interface with devices involving high security data
- make undiscoverable to any smart devices, e.g. printers
- disable bluetooth and remove at the hardware level when possible
- all computers involved must have not been used before in any capacity
- trust in both hardware function and distributor's policies:
  - search distributor and your nation's history for tampering or surveillance
  - peripherals are rotated only as needed, vetting is recommended
  - router is vetted and has no middleware from companies such as McAfee
- enter IP addresses directly if possible, otherwise:
  - set your local router DNS to 1.1.1.1 (Cloudflare) or 8.8.8.8 (Google)
- if data is stored, disconnect USB ports. Consider a hardware-toggled network card
- use a stripped, trustable, non-vendor version of Linux with the Tor browser:
  - do not modify any Tor browser settings, it helps remain anonymous
  - use a vetted VPN service with servers located outside of the nation and interested parties
    - this prevents resolving the IP address at the exit node
  - for data storage or handling: only visit necessary and controlled sites
  - for data lookup: carefully review which sites to visit
  - onionize all searches
  - firewall access off so only the Tor browser has network access
- all computers that store or handle data follow "online data handling" strategy

**Online data handling**  
- only create or access data when needed, and remove when provably unnecessary
- encrypt data using oldest PGP-based algorithm with no known concerns (it's more vetted)

**Closed-circuit network**  
- all are in the same closed-circuit LAN connection in secured environment
- any connection requires manual session initiation and acceptance on both sides
- consider different computers for long term vs. short term storage vs. transfer
- use only RAM for transfer-only computers so they cannot store data by accident

## Radio security
I don't know enough to describe how to safely use ham radio. I'm sure it's useful for listening to private lines, though, and is worth looking into.