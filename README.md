# 🥄 Sporky

A recipe manager for Windows, built for the kitchen. Browse your recipes, cook step by step with timers and unit conversions, plan meals, and build a shopping list. Your recipes are plain `.md` files in a folder you control: on your PC, a shared drive or a NAS.

<p align="center">
  <img src="screenshot%201.png" width="600" alt="Recipe library">
</p>

## Features

- **Recipe library:** search, filter by tags, star ratings, and grouping by meal type, cuisine and more
- **Cook mode:** tick off ingredients and steps, scale the quantity, adjust the text size, and use several timers at once
- **Unit conversions:** hold an ingredient to see it in grams, US and Australian cups, and more
- **Large mode:** one step at a time in big text, read out loud if you like
- **Meal plan and shopping list:** plan the week and get a combined shopping list
- **Your files, your folder:** no cloud, no account, no server

## Prerequisites

- Windows 10 or 11
- [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) (free from Microsoft)

## Setup

1. **Place `Sporky.exe` wherever you like:** locally or on a network share.
2. **Place a `Recipes` folder wherever you like.** The one included is a good starting point.
3. **Open `Sporky.exe`, click the ⚙️ cog**, and at the bottom set the location of your `Recipes` folder. Sporky reads its recipes from there.

### Example setups

| Setup | How it works |
|---|---|
| **Shared on a NAS** (what I use) | `Sporky.exe` and the `Recipes` folder both sit in a networked NAS folder, and everyone runs it from there. |
| **Own copy, shared recipes** | Each person keeps their own copy of `Sporky.exe`, and the `Recipes` folder sits in a shared location. Each copy needs its Recipes folder set in the cog menu. |

## Coming from another recipe app?

If you're moving from another recipe manager (Mealie, for example), you can have Claude (or another AI assistant) read your backup zip, convert the recipes to `.md` files, and lay them out like the example recipe included. It worked well for me.

## Screenshots

<p align="center">
  <img src="screenshot%202.png" width="1024" alt="Recipe page"><br><br>
  <img src="screenshot%203%20cook%20mode%20timers.png" width="1024" alt="Cook mode with timers"><br><br>
  <img src="screenshot%204%20cook%20mode%20conversions.png" width="1024" alt="Cook mode unit conversions"><br><br>
  <img src="screenshot%205%20meal%20plan.png" width="1024" alt="Meal plan"><br><br>
  <img src="screenshot%206%20shoppinglist.png" width="1024" alt="Shopping list">
</p>

---

---

<p align="center">
  If Sporky saves you some time in the kitchen, you can buy me a coffee ☕<br><br>
  <a href="https://ko-fi.com/Y4I52CVTA8">
    <img src="https://img.shields.io/badge/Support%20me%20on%20Ko--fi-72a4f2?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support me on Ko-fi">
  </a>
</p>
