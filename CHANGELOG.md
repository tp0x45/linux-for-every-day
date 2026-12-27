# Changelog

Changes by version, for all editions (Montenegrin, Bosnian, Serbian and English).

## 0.19.1, all editions (December 2026)

- The public repository has an English name: **github.com/tp0x45/linux-for-every-day**, and the site is at **tp0x45.github.io/linux-for-every-day**. The Introduction, Appendix E, the copyright page, the EPUB metadata, the site and the issue templates use the new address. Old github.com links redirect to the new name; the old site address does not.

## 0.19, all editions (December 2026)

- License: the book (text, images, and diagrams) is now under **CC BY‑NC‑SA 4.0** (Attribution-NonCommercial-ShareAlike) instead of CC BY‑SA 4.0. Teaching at schools and universities, libraries, and self-study count as non-commercial; commercial use, such as printing copies for sale or a paid course, needs the author's permission. The Introduction, the copyright page, the EPUB metadata, the README, the site and the contributing guide say so; contributors agree that the author may later publish their corrections under a more open CC license. Scripts stay under MIT.
- Commands that broke across two lines in the PDF now fit (chapters 7, 8, 16, 18, 22, 23, 25, 27, 30, 31 and 33): long comments are on their own line, and long commands continue on the next line with `\`. Chapter 33 uses `grep -E` instead of the obsolete `egrep`, which prints a warning on Ubuntu 26.04.
- 2.2: the switch to a longer development cycle cites the Linux Mint blog instead of a news article about the beta.
- Glossary, abbreviations and index: ACL, UID and GID, setgid, users and groups (32.10), WhatsApp, Signal, Superlight, Velocitty and X-Moto; disk encryption also points to chapter 3.
- EPUB: the description of the English edition is in English ("Working draft"), and in every edition it starts with a capital letter.

## 0.18, all editions (December 2026)

- Chapter 32 has a new section, 32.10 Users, groups, and access rights: UID and GID, root and `sudo`, managing accounts and groups from the terminal (table 32.3), a shared folder with setgid, ACLs for a single person, and closing your home folder. The box in 32.1 now points there instead of repeating the commands.
- New screenshots from the author's computer: figure 21.2 shows Inkscape with a diagram from this book open and the Export panel, figure 22.2 shows VLC playing a video, and figure 28.2 shows X-Moto, which is now also in table 28.2.
- Screenshots in the PDF and EPUB have a thin gray frame, so light windows stand out from the page; diagrams don't.
- 3.8: encryption is recommended on a home desktop too, though it matters most on a laptop; an older home computer without sensitive data can do without it.
- 9.8: the box on font licenses explains why fonts can't be copied from Windows to Linux even with a Windows license (the license covers use while that Windows is running), with a source, and lists what is legal.
- Table 14.1: WhatsApp as a web app gets an icon and notifications, and since July 2026 also voice and video calls, with a source.
- 16.5: PDFsam Basic is open source (AGPL); only PDFsam Enhanced is paid, with a source.

## 0.17, all editions (December 2026)

- All 35 diagrams redrawn in one style, legible in print: the canvas is 900 px wide (the full text width), the smallest text is about 7 pt and labels are 8.5–9 pt (before: 3.7–5.6 pt). The same shapes mean the same thing throughout: a dark hexagon is the kernel, a cloud is a server on the internet, a circle with an icon is a device or a person.
- Titles and notes are no longer inside the diagrams; the caption below and the text around them carry that. The one note that wasn't in the text (the torrent integrity check) moved into the caption of figure 18.3.

## 0.16.1, all editions (December 2026)

- Sources: Linux Mint 27 is out, so 15 notes that cited news about the beta now cite the official "What's new in Linux Mint 27" page, and 24.8 describes the published upgrade from Mint 22.3 (mintupgrade 2026.12.17.1 or later).
- Corrections: 3.8 no longer says that Ubuntu's documentation marks TPM encryption as beta (it doesn't); 4.1 no longer refers to the beta; the note on the Launchpad bug in 8.4 describes the maintainer's advice accurately; in 3.2 every character of the checksum must match.
- The Montenegrin, Bosnian and Serbian editions call a numbered section "odjeljak" (section), not "poglavlje" (chapter), as the English edition already does.
- Figures 7.7 and 19.1 are now referenced in the text; the fork diagram (31.2) uses a generic icon instead of a GitHub-like mark.
- PDF: tagged for screen readers, with the document language set and every image described (alt text), as the EPUB already was.
- Site: favicon, canonical link and a preview card when the link is shared.

## 0.16, all editions (December 2026)

- Diagrams in a new style, with icons and varied shapes: figure 8.3 (program, service, driver, device), 10.1 (with a sketch of the terminal), 17.1 (a real cloud and a line between "with you" and "on company servers"), 19.2 as a cascade, and 26.1 as concentric circles, with "User" in place of "You".
- Figure 2.3 now shows the whole Red Hat family: Fedora, CentOS Stream, Red Hat Enterprise Linux, and Rocky Linux and AlmaLinux; chapter 2 has a matching paragraph, and RHEL is in the list of abbreviations.
- Six new diagrams: communication services on Linux (14.1), Dropbox with version history (18.1), how a torrent works (18.3), safe remote access with a VPN or SSH (19.3), fork, branch and pull request (31.2), and how the cloud pools and slices resources (33.3). The later figures in chapter 18 are renumbered.
- Figures are introduced in the text: where the program is first mentioned, the reference is now in parentheses, for example "Welcome Screen (figure 4.1)"; elsewhere the sentence says what the figure shows.

## 0.15.1, all editions (December 2026)

- New screenshots from the author's Mint: figure 20.1 shows GIMP with a photo open, and figure 29.1 shows VS Code with a Python project and the built-in terminal. All editions now use the same figure 29.1.

## 0.15, all editions (December 2026)

Changes after the author's read-through of the Montenegrin edition, and the first checks on the final Linux Mint 27 (released December 18, 2026). Version 0.14 was not released separately; its change (figure 27.1) is included here.

**Whole book**
- Every table has a numbered caption above it that says what it shows (*Tabela 3.2 — …*); a table shorter than a page no longer breaks across pages, and a longer one repeats its header row.
- Figures are introduced in the text instead of "see figure…": the sentence says what the figure shows (*Figure 3.1 shows Rufus on Windows…*). Screenshot captions say whether they show Mint or Ubuntu.
- Two footnote numbers side by side are separated by a comma.
- Abbreviations are explained where they first appear (MOK, VPN, TPM, LUKS, GRUB, IPP, SSH, OCR, WSL and others), and Appendix D has a new table of 69 abbreviations.

**Changed content (all editions)**
- 2.2: clearer description of LMDE; 2.4: what a dock is; 2.5: DistroWatch; 2.8: where the live USB is explained.
- 3.6: a box on file systems (ext4, NTFS, FAT32, exFAT); 3.7: a box with the author's own experience and a caution about dual boot; 3.8: encryption on slow computers, and hardware-backed (TPM) encryption with its recovery key, requirements and status, with sources.
- 4.3: what the terminal and `sudo` are, before the first terminal box; 4.4: MOK explained, the blue-screen steps translated.
- 5.6: "keyboard shortcuts" in the title; 6.4: the root folder is not the root user; 6.5: how to eject a USB stick.
- 7.1: caution with .deb packages from websites; 7.10 and figure 7.6: Wine and Bottles aren't guaranteed to work.
- 8.4: printers on someone else's network, and turning off automatic adding (`cups-browsed`); 8.5: what a VPN is, DNS and DHCP.
- 9.1: support for Montenegrin is not yet fully refined.
- 12.5: a caution that electronic signatures are not yet widely used, and that the author hasn't tried signing on Linux.
- 13: when Thunderbird is worth it next to webmail; IMAP and POP explained.
- 17.6: "AI and academic integrity" (Montenegrin title).
- 18.1: Dropbox on several devices and its 30-day version history; 18.5: SSH, FTP and SFTP explained.
- 19.3: Freeplane is a desktop program; 19.4: what OCR is, and HPLIP for HP scanners.
- 20.2: size, format and compression in GIMP; 22.1: why codecs compress.
- 23.4: Pandoc with AI assistants, and how this book is made.
- 27.1: figure retaken in Superlight on the final Mint 27, and 27.2 describes its steps: the *Processes* tab, *Search*, **End Process** and the confirmation.
- 28.9: how to run a DOS game in DOSBox.
- 32.1: a box on users, groups and ownership; 33.9: the hybrid cloud.

## 0.13, Montenegrin, Bosnian, Serbian and English editions (December 2026)

Two new editions, adapted from the Montenegrin one.

**New editions**
- Bosnian edition (*Linux za svaki dan*, ijekavian): Bosnian forms (historija, sigurnost, opći, korišten, bit će), the *Bosnian* keyboard layout and the Europe/Sarajevo time zone in 3.6 and 4.7, and 12.5 on the electronic signature in Bosnia and Herzegovina (the Law on Electronic Signature, the four qualified issuers, IDDEEA certificates on ID cards, remote signing with e‑IDDEEA), and a local community in Appendix E.
- Serbian edition (*Linux za svaki dan*, ekavian, Latin script): *Serbian (Latin)* and Europe/Belgrade in 3.6 and 4.7, and 12.5 on the electronic signature in Serbia (the law, the qualified certificate on the ID card and open source PKCS#11 modules for Linux, SafeSign for Linux from Pošta Srbije, the free cloud certificate with ConsentID), and LUGoNS in Appendix E.
- The covers of the Montenegrin, Bosnian and Serbian editions, which share a title, name the edition.

**Changed content (all editions)**
- Chapter 9 covers Montenegrin, Bosnian and Serbian equally: locales and currencies (sr_ME, bs_BA, sr_RS@latin, sr_RS), interface translations, packages for each language (hunspell-bs, hunspell-sr, hyphen-sr), the three Latin layouts with the same letters on the same keys, the basic *Serbian* layout being Cyrillic, the layout variants, spell checking for each language, and a new troubleshooting row. The English chapter gets the same facts and a table of layouts.
- Introduction: the sentence saying the build scripts are in the same repository was removed; they are not in the public repository.
- Appendix D: two entries moved to their alphabetical place.

## 0.12, Montenegrin and English editions (December 2026)

The second- and third-priority items from the editorial review.

**New content**
- 32.8 "Services and drivers": systemd and `systemctl` (`status`, `--failed`, `restart`), `systemd-analyze blame`, kernel modules (`lsmod`, `lspci -k`, `lsusb`), proprietary drivers, and why you eject a USB drive. The former 32.8 is now 32.9.
- 24.8 "Upgrading to a new version of the system": steps before an upgrade, Ubuntu 24.04 → 26.04 (`do-release-upgrade`), Mint 22.3 → 27 with mintupgrade once Mint publishes the instructions.
- 17.7 "Local models" expanded: model size and quantization, a rough memory rule instead of a fixed number, a first try with Ollama, LM Studio, model licenses.
- 30.8 "Software for science and engineering": jamovi, PSPP, KiCad, FreeCAD, LibreCAD, QGIS, Wireshark, Avogadro, Stellarium, GeoGebra, Scratch.
- 18.2: a box on selective sync (Dropbox, Nextcloud, onedrive, Insync).
- 24.3: try restoring one file. 25.8: what to do, in order, when the disk is almost full. 3.1: a checklist item for programs you can't do without.
- Appendix A: SPSS, SolidWorks, Altium/Eagle, ArcGIS. Appendix D: kernel module, quantization, service (daemon), upgrade. Index updated.

## 0.11, Montenegrin and English editions (December 2026)

Based on an editorial review of version 0.10.

**Structure**
- **New chapter 19 "Organizing Everyday Work"** (*Organizacija svakodnevnog rada*) in Part IV: notes (Joplin, Obsidian), tasks (Thunderbird, Errands), diagrams and mind maps (draw.io, Freeplane), scanning and OCR (Document Scanner, OCRmyPDF), from paper to archive, remote access (Remmina, RDP/VNC, remote help), small tools (Bulky, bulk rename in Files, CopyQ). Chapters 19–32 are now 20–33; all cross-references, figures, footnotes, the index, and Appendix A were renumbered.

**New content**
- 1.5 rewritten as "Free software: freedoms, licenses, and community": free of charge vs. free software (freeware), copyleft vs. permissive licenses, open standards and vendor lock‑in, who makes open source software and how it's funded, how to contribute without programming. New diagrams d26 (price and rights, figure 1.2) and d27 (the development cycle, figure 1.3).
- New 4.10 "Your first week: one day, one goal", a seven-day plan with references.
- New 7.10 "Windows programs on Linux": the order of options (diagram d28, figure 7.6), Bottles step by step with Notepad++ (figure 7.7), Wine AppDB, why Wine isn't a sandbox.
- 30.2 Jupyter expanded: JupyterLab in a `venv`, cells and the kernel, *Restart Kernel and Run All Cells*, export, security, and an example notebook in `primjeri/jupyter/` (figure 30.1).
- Diagram d29 (from paper to archive, figure 19.2).
- Appendix A: draw.io, Freeplane, Thunderbird tasks, Errands, OCRmyPDF, Remmina, RustDesk, Bulky, CopyQ; Notepad++ through Bottles. Appendix D: copyleft, FOSS, freeware, OCR, open standard, permissive license, RDP/VNC, vendor lock‑in. Index updated.

**Corrections**
- 1.5: not every program in the book is free software; some cost nothing but are proprietary, and a few are paid. MPL described as weak (file-level) copyleft; MIT, BSD, and Apache as permissive.
- 1.6: Mint sends no usage data, Ubuntu asks during installation (26.9), and programs such as Chrome and VS Code follow their makers' own rules. Automatic updates apply to programs from the repositories and the store, not always to a standalone .deb or AppImage (7.5, 7.7).
- 1.7: Wine reference now points to 7.10. 7.9 and 19.1: Software Manager on Mint hides unverified Flatpaks (such as Joplin) by default, and how to show them.
- 9.3: the box on the Montenegrin Cyrillic letters с́ and з́ now starts from their Latin counterparts ś and ź and explains why с́ looks like ć.
- 3.2: a checksum shows that the file is intact; a box explains digital signatures (`gpg`) for authenticity.
- 18.3: Syncthing uses relays when a direct connection isn't possible, still encrypted end to end.
- 24 (backups): restoring after a bad update "usually takes a few minutes", not "two minutes."
- 29.3: VS Code costs nothing but isn't free software in the full sense (Code – OSS is MIT, Microsoft's build has its own license).
- 32.3: one logical core runs one thread at a time. 32.5: pages are "usually" 4 KB; the OOM killer chooses by `oom_score`.

## Earlier versions (summary)

- **0.10** (December 10, 2026): new acknowledgment; 1.3 and 1.5 expanded (embedded, edge, cloud, supercomputers; advantages of open source); new section on data centers, the cloud, and HPC (now 33.9) with diagram d25.
- **0.9** (December 9, 2026): new Appendix H "My Picks: a checklist for a new computer."
- **0.8** (December 9, 2026): new chapter "How an operating system works" (now 32); sources as footnotes; fonts, Secure Boot and MOK, VirtualBox, R and RStudio. English edition: the whole book translated; from here on, the English version number follows the master.
- **0.7** (December 9, 2026): the book is published on GitHub.
- **0.1–0.6**: first drafts of all chapters, screenshots from virtual machines, regional languages in chapter 9, electronic identification law (12.5), local communities (Appendix E).
