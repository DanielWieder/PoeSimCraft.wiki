# Welcome to the PoeSimCraft wiki!

### Synopsis

This project is for a desktop application allowing the user to simulate the crafting process of the video game Path of Exile. It allows the user to define a specific crafting process and see what the output would be over an arbitrarily large number of runs. This result can be compared to other crafting processes to discover the profitability of different techniques.

This project is in pre-alpha

### Installation

1. Create a database. Run the sql scripts in the database folder.
2. Update the app.config files in the PoeCrafting project with the connection string for the database.
3. Build and run the PoeCrafting project.

## To Do

### Pre/Alpha Feature List
Completed
* The user can define a crafting process and see what the result would be.
* The user can create item prototype matching a set of affixes
* The user can define the currency value of each item prototypes
* The user can define how much currency they want to spend on the crafting process
* The program will display how many items matching the prototypes have been created
* The user can view generated items that match item prototypes

Todo
* The program will display how much currency was spent at each step of the crafting process.
* The program will display how many times and what percentage of items reached each step of the crafting process.
* The program will use the currency amounts defined in the item prototypes calculate an estimated ROI
* When setting conditions, min/max affix values can be in terms of current value or max value
* When setting conditions, the min/max affix values will be automatically filled when the affix is selected and validated
* Update the database for 3.0

### Beta Feature List
* Add block chance to shields
* Add crit chance to weapons
* Add implicit data to items
* The Affix table in the database should have a display friendly name.
* The Affix table in the database should have a Tier property
* When setting conditions, min/max affix values can be in terms of current value or max value, or tiers
* When setting conditions, hybrid modifiers will have multiple min/max fields available

### R1 Feature List
* Add metamods
* Add Essences

### R2 Feature List
* The program will search stash tabs for on sale items that match steps in the crafting process and cost less than it would cost to craft. The user can specify a required savings amount per item.
* The program will auto-price item prototypes by searching for the cheapest item for sale that matches the criteria
