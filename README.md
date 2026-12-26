![Applyship: auto-apply for jobs](cover.png)

# Applyship

A desktop app that finds jobs and applies to them for you. It searches the job sites and Telegram chats you pick, tailors your resume, writes the cover letter, fills in the application form and answers recruiters. It asks you before sending an application, unless you turn on auto-send.

This repository holds the installers and updates. Before version 1.1.0 the app was called AutoJobApplyDesk.

## Download

Get the [latest release](https://github.com/Tiny-Shipyard/applyship/releases/latest) and pick the file for your system.

| System                                          | File          |
| ----------------------------------------------- | ------------- |
| macOS 13 or later, Apple silicon (M1 and newer) | `…-arm64.dmg` |
| macOS 13 or later, Intel                        | `…-x64.dmg`   |
| Windows 10 and 11                               | `…-setup.exe` |
| Ubuntu 22.04 or later, x64                      | `…-amd64.deb` |

## Requirements

- Google Chrome
- A Claude, ChatGPT or Gemini subscription and its command-line tool: Claude Code, Codex or Antigravity CLI

Importing a PDF resume, Gmail and Google Calendar work only with a Claude subscription.

## Install

**macOS:** open the `.dmg` and drag the app to Applications. Don't run it from the disk image: it can't update itself there.

**Windows:** run the `.exe`. The installer isn't signed yet, so Windows may warn about an unknown publisher. Click **More info**, then **Run anyway**.

**Ubuntu:** open a terminal in the folder with the file and run `sudo apt install ./applyship-*-amd64.deb`.

## Updates

The app looks for a new version when it starts and every six hours, and downloads it in the background. It installs the update when you quit, or right away if you click **Update** at the bottom of the menu. On Ubuntu it waits for that click and then asks for your password.
