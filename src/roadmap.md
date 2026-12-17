# Roadmap

The work runs in seven phases, one after the other. A first prototype showed that the game can run against a replacement server; the phases below build the real thing. Each part gets its own repository, created when its work begins.

| Phase | Status |
| --- | --- |
| [1. Redirect plugin](#1-redirect-plugin) | Done |
| [2. Tools for the game data](#2-tools-for-the-game-data) | Planned |
| [3. Server](#3-server) | Planned |
| [4. Manager](#4-manager) | Planned |
| [5. Testing with players](#5-testing-with-players) | Planned |
| [6. First public release](#6-first-public-release) | Planned |
| [7. Translation plugin](#7-translation-plugin) | Planned |

## 1. Redirect plugin

**Done.** The plugin that redirects the game to the server and forwards the game's log was written anew, in the Plugins repository, and released as version 0.4.0.

- [x] Publish the Plugins repository
- [x] Test the redirect plugin in the game
- [x] First release

## 2. Tools for the game data

**Planned.** The server needs data from the game, such as quest, battle and gacha definitions. The tools that prepare it are brought together in one place.

- [ ] One set of tools that prepares all the data the server reads
- [ ] A single data package with a manifest, so the manager can check it before installing it

Game data is never published in any repository.

## 3. Server

**Planned.** The real server is written in Rust and answers the game.

- [ ] Create the Server repository, and the Common repository for the code the manager will share
- [ ] Shared code for the server and the manager, such as reading the configuration
- [ ] Start-up, login, the menu data and the game's log
- [ ] The screens the prototype already answers: main menu, profile, training, gacha, exchange, present box, decks, stamina, quests, battles, daily quests, login bonus, shop, missions, expeditions, KMF and pilot upgrades, costumes
- [ ] Game rules as editable files, with local changes kept apart from the defaults
- [ ] Tests on small anonymised samples, so no account data is ever published

## 4. Manager

**Planned.** The manager is a command-line program that sets up and runs the server on a PC.

- [ ] Create the Manager repository
- [ ] Accounts: create a new one or import a saved one, edit, show and delete; an account is never overwritten
- [ ] The server: set it up (settings, certificate, game data), start it, and later stop it and show its status
- [ ] Updates: install a newer server after showing what changed, check for a newer manager, install a data package
- [ ] A certificate trusted only for the server's address, and for nothing else

## 5. Testing with players

**Planned.** Testers play on the new server and report what goes wrong.

- [ ] A general test of the battles
- [ ] A test of every screen that was built but never tried in the game
- [ ] A template for test reports

## 6. First public release

**Planned.**

- [ ] An easy way to install the plugin on an ordinary PC
- [ ] The installation guide, tried by someone on an everyday PC
- [ ] A start program that launches the game with its plugins and the chosen account

## 7. Translation plugin

**Planned.** A second plugin shows the story in other languages. It comes last, once the game runs on the new server.

- [ ] Load translations for the story and replace the text in the game
- [ ] Keep the game running untranslated when a translation file is missing or broken
- [ ] Translations written by people, not by machine

## Later

- New accounts and the tutorial
- The guild, the arena and the multi-front battles
- Chat
- Times shown correctly on PCs outside Japan
