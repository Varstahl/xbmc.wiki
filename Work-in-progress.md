This fork is a WIP of the [primevideo.com](https://www.primevideo.com/) support for [Sandmann79](https://github.com/Sandmann79)'s Kodi plugin [Amazon VOD](https://github.com/Sandmann79/xbmc/tree/master/plugin.video.amazon-test).

[Original issue #22](https://github.com/Sandmann79/xbmc/issues/22)

## Installation

With the original Sandmann79's **Amazon VOD** installed in Kodi ([procedure described in this README](https://github.com/Sandmann79/xbmc/blob/master/README.md)), you can copy the [new files](https://github.com/Varstahl/xbmc/tree/master/plugin.video.amazon-test) over `%AppData%\Kodi\addons\plugin.video.amazon-test` (windows) or `~/.kodi/addons/plugin.video.amazon-test` (linux).

**As of today the codebase is still not ready. Only install it if you want to check the progress or help debug/development.**

After you updated Kodi's addon with my code **you MUST re-authenticate**. Since the procedure is slightly different, the cookies you have in cache won't work.

## New options

In order to support primevideo.com, a few changes had to be made to the codebase. After selecting "Other (primevideo.com)" as a country, you will have to select the proper area, from the four available: **ROE_EU**; **ROW_EU**; **ROW_FE**; **ROW_NA**. The last two are for asian countries and north american countries (possibly south american too?). I'm not too sure of the first two though, I only know that Italy (and Spain?) are in the **ROE_EU** area, you'll have to figure yours by yourself, either by [sniffing the traffic](#how-do-i-find-out-the-correct-area) or by trial and error.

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

#### The basic of web proxies



## A virus?

The original addon by Sandmann has the file `plugin.video.amazon-test/tools/userinput.exe`, which contains AutoHotKey code which triggers some antivirus. While the original purpose of it is unknown to me, it's perfectly safe to remove it and never use its functionalities (whatever those may be, I didn't investigate the subject).