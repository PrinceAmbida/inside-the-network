# Inside the Network

A Unity (C#) game that teaches how computer networks work. Each level covers one layer of the OSI model and one security threat.

SJSU senior design project, 2026. Built by a team of three.

## Play it in your browser

| Layers | Threats | Made by | Link |
|---|---|---|---|
| Application | Exploit | **Prince Erzel Ambida** | [Play](https://princeambida.itch.io/application-layer) |
| Session | Hijacking | **Prince Erzel Ambida** | [Play](https://princeambida.itch.io/session-layer) |
| Presentation, Data Link | Phishing, Spoofing | Padmavathy Elencheliyan | [Play](https://padmae.itch.io/inside-the-network) |
| Transport, Network | Denial of Service, Man-in-the-Middle | Ye Yuan | [Play](https://yeyuan9.itch.io/inside-the-network-transport-network-layers) |

[Demo videos](https://drive.google.com/drive/folders/1CWV_RWbuc_rgF7uR-YurfzZKjzubUgU-?usp=drive_link)

## My part

**Application Layer** ([code](UnityGame/LevelTemplates/ApplicationLayer/Assets/Scripts))
The player carries client requests to the right server: HTTP, HTTPS, DNS, SMTP, IMAP, FTP or SSH. Some requests need a DNS lookup first. The game keeps score, runs a timer, and explains each answer.

**Session Layer** ([code](UnityGame/LevelTemplates/SessionLayer/Assets/Scripts))
Four short rounds on how a session works:

- **Handshake:** set up each client's session in the right order, and reject the ones that fail the login check
- **Token:** pass the token so only one side sends at a time
- **Checkpoint:** save progress so a dropped link doesn't restart the transfer
- **Quiz:** review questions

## Open the source

1. Install Unity 2022.3.62f3.
2. In Unity Hub, choose **Add project from disk** and pick `UnityGame/LevelTemplates/ApplicationLayer` or `UnityGame/LevelTemplates/SessionLayer`.

## Folders

| Folder | What's in it |
|---|---|
| `UnityGame/LevelTemplates` | A Unity project, package or Windows build for each finished layer |
| `UnityGame/CurrentImplementation` | A Windows build with the menu and some levels |
| `UnityGame/SourceCode` | Shared C# scripts |
| `docs` | The early design document |

## Team

Prince Erzel Ambida, Ye Yuan and Padmavathy Elencheliyan. Advisor: Ahmed Banafa.
