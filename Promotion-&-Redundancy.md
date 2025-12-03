# Overview

Now that everything is networked, we want to promote the AWS server to an ADDS server to act as a secondary Domain Controller.

## Installation

The role promotion and installation is the same as we've done before, simply add roles and features, select ADDS, promote to Domain Controller, and restart whenever prompted.

<img width="397" height="178" alt="image" src="https://github.com/user-attachments/assets/55512613-ddbd-4170-b6f6-624f2a773e45" />

The only difference in the install is that we want to select "Replicate from:" and chose our existing AD, that way we mirror it.

<img width="543" height="65" alt="image" src="https://github.com/user-attachments/assets/6dcdd629-0eb0-4470-b7aa-13c11cfefaf6" />
