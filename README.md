# Fieldnote

A farm-management app for crop plots, livestock groups, harvests, sales, health observations, food stores, and reminders.

## Run it

Open this folder in VS Code and start Live Server from `index.html`, or open `index.html` in a modern browser. There is no build step.

## First-use notes

- Create an account, then enter the farm name, region, country, property size, and farm type.
- Accounts and records are stored in this browser on this device. The sign-in screen is a local prototype. It does not provide server-backed identity or secure access against someone who can use the same browser profile.
- There is no cloud sync or shared access across devices. Use **Export backup** to download a JSON copy of the current account's farm data.
- Food-store estimates are simple planning signals, not a formal famine forecast.
- Health entries are for observations. Diagnosis and treatment should be handled by qualified local agricultural or veterinary professionals.
- Clearing browser storage removes accounts and records on that device.

## Main features

- Overview of crop progress, livestock totals, harvest quantities, and sales
- Searchable crop plot list
- Forms to add crop, livestock, harvest, sale, health, and food-store records
- Edit and delete controls for crop, livestock, harvest, sale, health, food-store, and reminder records
- Harvest quantities feed available crop stock. Sales deduct from that stock or from the selected livestock group's head count.
- A harvest can reserve part of its quantity for Food stores. The reserved amount appears there and is excluded from crop stock available for sale.
- Food-store days-of-supply compared with a user-set buffer
- Reminders stored with the farm workspace
- JSON backup download from the header
- Account registration, login, logout, and farm property setup
- Responsive layout for desktop and mobile screens
