# Welcome to the PoeSimCraft wiki!

### Synopsis

This project is for a desktop application allowing the user to simulate the crafting process of the video game Path of Exile. It allows the user to define a specific crafting process and see what the output would be over an arbitrarily large number of runs. This result can be compared to other crafting processes to discover the profitability of different techniques.

This project is still in the earliest stages. 

### Motivation

A short description of the motivation behind the creation and maintenance of the project. This should explain why the project exists.

### Installation

1. Create a database. Run the sql scripts in the database folder.
2. Update the app.config files in the PoeCrafting project with the connection string for the database.
 * Add assembly information files to the projects or delete them from the project. I'll fix this in the next update.
3. Build and run the PoeCrafting project.

Tests

Make sure to update the test app.config file.

License

No License at the moment.

## To Do

### Feature List
* The user can define a crafting process and see what the result would be.
* The user can create item prototype matching a set of affixes
* The user can define the currency value of each item prototypes
* The user can define how long they want the crafting process to go on for. This can either be in terms of total currency spent or until a specific number of item prototypes have been created
* The program will track how much currency was spent at each step of the crafting process.
* The program will track how many times and what percentage of items reached each step of the crafting process.
* The program will track how many items matching the prototypes have been created
* The program will use the currency amounts defined in the item prototypes calculate an estimated ROI
* The user can view generated items that match item prototypes
* The user can update the currency amount for specific generated items that match item prototypes to get a better estimate of the ROI
* The program will search stash tabs for on sale items that match steps in the crafting process and cost less than it would cost to craft. The user can specify a required savings amount per item.

### Missing Capabilities (Tech Debt)
* Shields are missing block chance
* Weapons are missing crit chance
* No items have implicit data
* Metamods are not supported
* Essences are not supported
* The Affix table in the database should have a display friendly name.
* The Affix table in the database should have a Tier property
