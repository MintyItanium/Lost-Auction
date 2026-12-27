---
title: Lost-Auction
---

<style>
  :root { color-scheme: dark; }
  body {
    background-color: #12101e;
    color: #dbe2ea;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
    line-height: 1.65;
    max-width: 880px;
    margin: 0 auto;
    padding: 2.5rem 1.25rem 4rem;
  }
  h1 {
    text-align: center;
    color: #948de0;
    font-size: 2.6rem;
    letter-spacing: .02em;
    margin-bottom: .75rem;
  }
  h2 {
    color: #948de0;
    border-bottom: 2px solid #5a4fcf;
    padding-bottom: .35rem;
    margin-top: 2.5rem;
  }
  h3 { color: #b5b0e9; margin-top: 1.75rem; }
  h4 { color: #b5b0e9; }
  a { color: #948de0; text-decoration: none; }
  a:hover { text-decoration: underline; }
  code {
    background-color: #1c232c;
    border: 1px solid #303a46;
    border-radius: 6px;
    padding: .15em .4em;
    font-size: .92em;
  }
  pre {
    background-color: #161c22;
    border: 1px solid #303a46;
    border-radius: 8px;
    padding: 1rem;
    overflow-x: auto;
  }
  pre code { background: none; border: none; padding: 0; }
  table {
    border-collapse: collapse;
    width: 100%;
    display: block;
    overflow-x: auto;
    margin: 1rem 0;
  }
  th, td {
    border: 1px solid #303a46;
    padding: .55rem .8rem;
    text-align: left;
  }
  th { background-color: #1c232c; color: #b5b0e9; }
  tr:nth-child(even) td { background-color: #141a21; }
  hr { border: none; border-top: 1px solid #2b333d; margin: 2.5rem 0; }
  blockquote {
    border-left: 4px solid #948de0;
    background-color: #161c22;
    margin: 1rem 0;
    padding: .75rem 1rem;
    color: #aeb9c6;
  }
  ul, ol { padding-left: 1.6rem; }
  li { margin: .3rem 0; }
  img { max-width: 100%; }
</style>

# Lost-Auction

<p align="center">
  <img alt="PaperMC 1.21 to 26.4" src="https://img.shields.io/badge/PaperMC-1.21--26.4-blue">
  <img alt="Java 21 or newer" src="https://img.shields.io/badge/Java-21%2B-orange">
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-green">
</p>

An auction house plugin for PaperMC (and ShreddedPaper) servers — fixed-price listings, timed auctions, search and filtering, auction history, and admin tools.

**Download:** [Modrinth](https://modrinth.com/plugin/lost-auction) · **Source:** [Codeberg](https://codeberg.org/MintyItanium/Lost-Auction)

## Requirements

- PaperMC 1.21-26.4 or [ShreddedPaper](https://multipaper.io/shreddedpaper.html) 1.21.11-26.4
- VaultAPI
- [EssentialsX](https://essentialsx.net/)
- Java 21+

## Features

### Core Auction System

- **Fixed Price Selling**: Sell items at a set price - instant purchase
- **Real Auctions**: Start with a minimum bid, accept higher bids until time expires
- **Auction History**: Track all your past auctions and bids, and search by item name

### Search & Filtering

- **Item Search**: Search auctions by item name
- **Price Filtering**: Filter by Price
- **Category Filtering**: Browse auctions by categories

### Configuration Options

- **Max Listings Per Player**: Prevent spam with configurable limits
- **Categories**: Fully configurable auction categories through `categories.yml`

### Administrative Tools

- **Force End Auctions**: Admin command to end auctions early
- **View All History**: Admin access to complete auction history (WIP)
- **Logging**: debug logs written to `plugins/LostAuction/logs/debug-YYYY-MM-DD.log`

**Category Configuration:**

- `name`: The display name shown to players
- `item`: The Minecraft material used as the button icon
- Add/remove categories as needed
- Use any valid material name

## Installation

Place the jar file in your server's `plugins/` folder, along with Vault and EssentialsX, then start the server.

## Usage

### Player Commands

| Command                             |                                       | Permission                 |
| ------------------------------------- | ------------------------------------- | -------------------------- |
| `/auction`                            | Open the auction house GUI            | `lost.auction`             |
| `/auction sell <price>`               | Put item in your hand up for fixed-price sale | `lost.auction`             |
| `/auction auction <starting_price>`   | Put item in your hand up for a auction | `lost.auction`             |
| `/auction history`                    | View your personal auction history    | `lost.auction`             |
| `/auction search`                     | Open search and filter interface      | `lost.auction`             |
| `/auction autoclaim`                  | Toggle autoclaiming auctions          | `lost.auction`             |
| `/auctionadmin`                       | Open admin panel for auctions         | `lost.auction.admin`       |
| `/auction fullhistory`                | View all auction history              | `lost.auction.fullhistory` |

### Permissions

- `lost.auction`: Use the auction house and most commands (default: all players)
- `lost.auction.admin`: Administrative commands for moderation staff (default: operators)
- `lost.auction.fullhistory`: View all auction history (default: operators)

## Building and Testing

Use **JDK 21** to build.

```bash
git clone https://codeberg.org/MintyItanium/Lost-Auction.git
mvn clean package
```

Place the jar file in `/target` into your server `plugins/` folder, along with Vault and EssentialsX, then start the server.

## Credits

Thanks to Caleb Graham and OJCream for assisting on this project, helping develop it, giving advice, and testing it.

Thanks to OGCraft.org's staff and its community for adopting the plugin so early, and all the valuable feedback and bug reports that have resulted from it.

#### Notes

https://bstats.org/plugin/bukkit/Lost%20Auction/32291

#### Security Policy

##### Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.4.x   | ✅ |
| 1.3.x   | ✅ |
| 1.2.x   | ❌ |
| 1.1.x   | ❌ |

##### Reporting a Vulnerability

You can report a vulnerability at https://github.com/MintyItanium/Lost-Auction/security/advisories/new
