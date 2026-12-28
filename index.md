---
title: Lost-Auction
---

<div style="background-color: #E2D9F3; padding: 24px; border-radius: 10px; color: #1E1B2E;">

# Lost-Auction

<p align="center">
  <img alt="PaperMC 1.21 to 26.4" src="https://img.shields.io/badge/PaperMC-1.21--26.4-blue">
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

Thanks to OGCraft's staff and its community for adopting the plugin so early, and all the valuable feedback and bug reports that have resulted from it.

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
