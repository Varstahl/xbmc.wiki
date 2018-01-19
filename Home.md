This fork is a WIP of the [primevideo.com](https://www.primevideo.com/) support for [Sandmann79](https://github.com/Sandmann79)'s Kodi plugin [Amazon VOD](https://github.com/Sandmann79/xbmc/tree/master/plugin.video.amazon-test).

[Original issue #22](https://github.com/Sandmann79/xbmc/issues/22).

## Installation

With the original Sandmann79's **Amazon VOD** installed in Kodi ([procedure described in his README](https://github.com/Sandmann79/xbmc/blob/master/README.md)), you can copy the [new files](https://github.com/Varstahl/xbmc/tree/master/plugin.video.amazon-test) over `%AppData%\Kodi\addons\plugin.video.amazon-test` (windows) or `~/.kodi/addons/plugin.video.amazon-test` (linux).

**As of today the codebase is still not ready. Only install it if you want to check the progress or help debug/development.**

After you updated Kodi's addon with my code **you MUST re-authenticate**. Since the procedure is slightly different, the cookies you have in cache won't work.

## New options

In order to support primevideo.com, a few changes had to be made to the codebase. After selecting `Other (primevideo.com)` as a country, you will have to select the proper area, from the four available: **ROE_EU**; **ROW_EU**; **ROW_FE**; **ROW_NA**. The last two are for asian countries and north american countries (possibly south american too?). I'm not too sure of the first two though, I only know that Italy (and Spain?) are in the **ROE_EU** area, you'll have to figure yours by yourself, either by [sniffing the traffic](#how-do-i-find-out-the-correct-area) or by trial and error.

![newoption](https://user-images.githubusercontent.com/284077/35077646-a1e7edcc-fbfe-11e7-99c2-1fefea338229.jpg)

**Note:** unless you're sniffing the traffic for debugging purposes, you shouldn't disable SSL certificate validation, it's quite the security issue.

## How do I find out the correct area?

In short, after you successfully login to primevideo.com you will have a number of connections to different websites. The easiest to check is `fls-<something>.amazon.com`, where you can find a number of GET and POST request. You want to look for the `marketplaceId` value, the areas are as follow:

| Area   | marketplaceId  |
| ---    | ---            |
| ROE_EU | A3K6Y4MI8GDYMT |
| ROW_EU | A2MFUE2XK8ZSSY |
| ROW_FE | A15PK738MTQHSO |
| ROE_NA | ART4WZ8MWBX2Y  |

### Okay, but how do I actually do it?

There are a number of tools for this purpose, [tcpflow](https://github.com/simsong/tcpflow/wiki/tcpflow-—-A-tcp-ip-session-reassembler), [WireShark](https://www.wireshark.org/), [Charles (Web Proxy)](https://www.charlesproxy.com/), [Fiddlr](https://www.telerik.com/fiddler) and many, many more. The procedures change based on the OS and application, but the concept stays the same. Since I'm currently typing from a Win installation, I'll describe the procedure for _Fiddlr_, my tool of choice on this platform.

#### The basics of web proxies

Charles, Fiddlr and any other web proxy I've used in the past 20 or so years, have a very similar structure:

![fiddlr](https://user-images.githubusercontent.com/284077/35107817-2edffd96-fc72-11e7-9631-59aadc5fb3d8.jpg)
* **Log area**: where each individual logged request/response can be selected;
* **Request area**: where you can analyze what you sent to the server;
* **Response area**: where you can analyze what the server replied to your request.

#### The nitty-gritty

The easiest way to give it a go on Windows is to load Fiddlr, then Internet Explorer (best web reverse engineer tool of my life) and go to any web page. The log area in Fiddlr will start picking up a number of different hits and SSL tunnels, that's how you know you're doing it right. You can for the moment go to `File => Capture traffic` menu and disable the logging until you've enabled SSL certificate forging, which is require to debug traffic over SSL/TLS connections.

Go to `Tools => Options => HTTPS` and do just that:

![sslforge](https://user-images.githubusercontent.com/284077/35108290-76d5c8b4-fc73-11e7-970b-7fe95b4c0aa9.jpg)

At this you are able to intercept and decrypt all the SSL/TLS connections. Browsers won't be too happy though. Depending on which one you're using you might be able to go through primevideo.com just fine ignoring the warnings, or you might need to put Fiddlr's CA in the trusted root. If you're unsure what I just said means you shouldn't be fiddling with it, which is exactly why I'm not going to explain it any further.

Now you should be browsing primevideo.com to your heart's content and logging every second of it (provided you remembered to re-enable capturing after enabling SSL forging). Pick any `fls-<something>.amazon.<tld>` that doesn't point to `/<digit>/aiv-web-player/<whatever>` and look in the WebForms (find it in the response area).

![area](https://user-images.githubusercontent.com/284077/35108895-109b3a14-fc75-11e7-950b-5d01f1240d01.jpg)

You can see the `marketplace` with the name (in my case `roe_eu`), and the `marketplaceId` (in my case `A3K6Y4MI8GDYMT`).

Congratulations! You just learnt to decrypt TLS encrypted HTTP traffic!

**Note:** you can use Fiddlr or similar plugins even with Kodi. If you're sniffing traffic from the addon, you should enable the option in the settings which disables SSL certificate verification ([check the area setting image for reference](#new-options)).

**VERY IMPORTANT NOTE: do NOT send under any circumstance, no matter who requests it, the captured logs from any of the software you just learnt to use. They may contain extremely valuable information which would enable a malicious user to bypass logins and go straight to your personal information and in even worse cases to your credit cards information. Feel free to play with it, but never share the captured files unless you know how to clean them up.**

## A virus?

The original addon by Sandmann has the file `plugin.video.amazon-test/tools/userinput.exe`, which contains AutoHotKey code which triggers some antivirus. Its original purpose is to switch between browser modes and to input age restriction PINs, but it's perfectly safe to remove it and never use its functionalities. It should be now obsolete anyway, with Kodi's Adaptive InputStream mode.