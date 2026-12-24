# Relay RTS: playtest builds

A modern-military, low-poly real-time strategy game for one to eight players, alone against the computer or together at home or over the internet. These are test versions.

## Download 0.16.0

- [Windows 10 or 11, 64-bit](https://github.com/TreyCarey/relay-rts-releases/releases/download/v0.16.0/Relay-RTS-0.16.0-Windows.zip)
- [Mac with Apple silicon, macOS 14 or newer](https://github.com/TreyCarey/relay-rts-releases/releases/download/v0.16.0/Relay-RTS-0.16.0-macOS.zip)

Other versions are under [Releases](https://github.com/TreyCarey/relay-rts-releases/releases). You need only the ZIP: no account and no other software. Ignore the files called "Source code"; they hold only this page.

## Windows

1. Right-click the ZIP, choose **Extract All**, and extract it.
2. Open the extracted folder and run **RelayRTS.exe**. Keep it together with the other files.
3. The test build is not signed. If "Windows protected your PC" appears, choose **More info**, then **Run anyway**. If Smart App Control blocks it with no way on, leave that protection on.

## Mac

1. Open the ZIP and move **Relay RTS** to Applications.
2. Open it. If macOS cannot check the app, go to **System Settings > Privacy & Security** and choose **Open Anyway**.

## Play together over the internet

Each at home, with your own internet connection. No router settings and no accounts. Two short codes go back and forth, so have a chat or a call open.

1. Both: the same version (bottom left of the menu). Open **Multiplayer** and type your name.
2. **Host:** choose **Host a match**, then **Invite over the internet**. Choose **Copy** and send the invite code to your friend. Leave that page open.
3. **Friend:** paste the code under **Join**. The game shows a **reply code**. Choose **Copy** and send it back. Leave that page open too.
4. **Host:** paste the reply code into the second field. Within a few seconds your friend is in the lobby.
5. Choose teams. Your friend chooses **Ready**, the host chooses **Start match**.

If Windows or macOS asks whether the game may use the network, allow it. The question can be hidden behind the game.

A code is good for the lobby it was made in. If the host leaves the lobby or restarts the game, make new ones. The codes contain your internet addresses, so give them only to people you know.

If it does not work:

1. Make new codes: both go back to the menu, and start again from step 2.
2. Change places: the other one hosts.
3. If the game says that a router opens a different door for every connection, or it still does not work, use Tailscale. It is free for personal use and connects computers whatever the routers do:
   - Both install it from [tailscale.com/download](https://tailscale.com/download). One of you signs in and invites the other under **Users** on its website, or shares their computer from the **Machines** page.
   - When both show as connected, the host opens **Host a match** and **Invite over the internet**. The page now also shows an address that begins with `100.`
   - The other types that address under **Join**. No codes are needed.
4. Avoid guest, hotel, school and mobile phone networks. Many of them block direct connections. Turn off other VPNs.

## Play together at home

Everyone needs the same version and the same home network.

1. Everyone: **Multiplayer**, then type your name.
2. One player: **Host a match**. If Windows asks about the network, allow **Private networks**.
3. The others: **Join** next to the match, or type the address on the host's screen under **Join by address**.
4. The others choose **Ready**; the host chooses **Start match**.

New here? Start with **Learn to play**.

## Updating

From version 0.9.1 the game looks for new versions when it starts. **What's New** in the menu shows them (called **Updates** before 0.12.0), and **Download & Install** puts the latest in place. No account or key is needed. Settings, saves and recordings stay on your computer.

Versions 0.4.0 to 0.9.0 ask for an access key on that page. You do not need one: download the newest version here once, and later updates work from the menu.
