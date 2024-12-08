# Why combine User Stories & Frontend Routes?
Because I feel like both pages say the exact same thing with different wording. Delivering this hybrid version saves time.

## `/`
On the `/` page:
* Logged-out users are presented with a simple landing page.
* Logged-in users are redirected to `/loadouts`.

## `/loadouts`
On the `/loadouts` page:
* All users are shown a list of the ten most recently posted loadouts, in a summarized form.
* If one of the loadouts happens to be owned by the current logged-in user, Edit and Delete buttons appear in that loadout's cell.

## `/loadouts/:loadoutId`
On the `/loadouts/:loadoutId` page:
* All users will see all of the necessary information on a loadout. 
* Logged-in users will see a button allowing them to copy the loadout.
* The owner of the loadout will see an edit button allowing them to edit the loadout.

## `/loadouts/new`
On the `/loadouts/new` page:
* Session authentication is required. All logged-out users are redirected to the landing page.
* Logged-in users are given all the necessary tools to build their own loadout. A "Create" button at the bottom of the page will finalize the process, which will then redirect them to the `/loadouts/:loadoutId` page of their creation.

## `/loadouts/random`
On the `/loadouts/random` page:
* All users are redirected to a random `:loadoutId` that exists. The page itself has no content.

## `/profile`
On the `/profile` page:
* Session authentication is required. All logged-out users are redirected to the landing page.
* Logged-in users are redirected to their `/profile/:userId` page.

## `/profile/:userId`
On the `/profile/:userId` page:
* All users are shown a list of that user's loadouts, sorted by newest first, in a summarized form. A toggle button will allow them to switch to oldest first.
* The owner of the profile will see Edit and Delete buttons for every loadout on the list.
* (Stretch Goal) The owner of the profile will be able to display their favorite part of each loadout category (e.g. Favorite Secondary: ARC-9000).
* (Stretch Goal) Logged-in users can display up to 5 different Primary Weapons from their existing loadouts in a "trophy case" style module.
