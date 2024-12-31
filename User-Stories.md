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
* All users will see all of the necessary information on a loadout. All edit controls are disabled.


## `/loadouts/:loadoutId/edit`
On the `/loadouts/:loadoutId/edit` page:
* The owner of the existing loadout will be provided all controls to edit all details EXCEPT the current Ship. A "Submit" button at the bottom of the page will finalize the process, which will then redirect them to the `/loadouts` page.

## `/loadouts/new`
On the `/loadouts/new` page:
* Session authentication is required. All logged-out users are redirected to the landing page.
* Logged-in users are given all the necessary tools to build their own loadout. A "Create" button at the bottom of the page will finalize the process, which will then redirect them to the `/loadouts` page.
