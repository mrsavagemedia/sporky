<p align="center">
  <img src="icon lettuce.png" width="160" alt="Sporky icon">
</p>

<h1 align="center">Sporky</h1>

<p align="center">
  <b>A recipe manager for Windows, built for the kitchen.</b><br>
  Browse and import your recipes, cook step by step with timers and unit conversions, plan meals, and build a shopping list.<br>
  Your recipes are plain <code>.md</code> files in a folder you control.
  Optimised for vertical displays too for wall-mounted displays etc.
</p>

<p align="center">
  <a href="https://dotnet.microsoft.com/download/dotnet/10.0"><img src="https://img.shields.io/badge/.NET-10-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 10"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0F6E56?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 and 11">
  <a href="https://ko-fi.com/Y4I52CVTA8"><img src="https://img.shields.io/badge/Ko--fi-support-72a4f2?style=flat-square&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
</p>

<p align="center">
  <img src="screenshot main.png" width="1024" alt="Recipe library">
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

### View a recipe before you start cooking
<p align="center">
  <img src="screenshot%202.png" width="800" alt="Recipe page">
</p>

### Cook mode, with timers built in
Times in a recipe (minutes and seconds) are found automatically, so a tap starts a timer. Sporky can also read each step aloud with Windows text-to-speech. Icons appear based on keywords in each step, such as a pot for "cook" or an oven for "bake".
<p align="center">
  <img src="screenshot%203%20cook%20mode%20timers.png" width="800" alt="Cook mode with timers and step icons">
</p>

### Unit conversions
Hold an ingredient to see it in other units. With the calculator at the top switched on, tapping a step converts its amounts too. Conversions in green are exact, such as weight to weight or volume to volume. The others are a rough guide.
<p align="center">
  <img src="screenshot%204%20cook%20mode%20conversions.png" width="800" alt="Cook mode unit conversions">
</p>

### ADHD/Large mode
Focus on one step at a time.
<p align="center">
  <img src="screenshot largemode.png" width="500" alt="Settings">
</p>

### Meal plan
Add recipes to a meal plan, and Sporky suggests others that share their ingredients.
<p align="center">
  <img src="screenshot%205%20meal%20plan.png" width="800" alt="Meal plan with suggestions">
</p>

### Shopping list
The meal plan builds a shopping list, adding matching ingredients together into total quantities.
<p align="center">
  <img src="screenshot%206%20shoppinglist.png" width="800" alt="Shopping list">
</p>

### Make it yours
Adjust most things to your liking: font sizes, themes, tags and more.
<p align="center">
  <img src="screenshot settings.png" width="500" alt="Settings">
</p>

### Additional features

### Packs
Add multiple recipes to a pack to create specialised shopping lists - eg. you have an event coming up and you're going to cook 3 extra recipes, but don't want them on the meal plan.
### Make
Type ingredients you have in, and Sporky will find recipes that contain those ingredients.
### Star ratings
Add stars to determine the quality of a recipe/meal.
### Notes
Notes sections for both "the author" - notes that came with the recipe. And "personal notes" so you can add anything to your tastes - eg. add less chili next time...

---

---

<p align="center">
  <img src="icon-lettuce.png" width="48" alt=""><br>
  If Sporky saves you some time in the kitchen, you can buy me a coffee ☕<br><br>
  <a href="https://ko-fi.com/Y4I52CVTA8">
    <img src="https://img.shields.io/badge/Support%20me%20on%20Ko--fi-72a4f2?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support me on Ko-fi">
  </a>
</p>
