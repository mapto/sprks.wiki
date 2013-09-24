This page describes an usability issue growing in complexity that is currently unresolved. It has to do with the main interface of SPRKS - the policy control page.

## Context
Currently the way the simulation works is that users can set a combination of policy mechanisms for a combination of 27 contexts. These include three dimensions with three values each:
* employees
  * executives
  * office workers
  * road workers
* location
  * office
  * home
  * public location
* device
  * desktop computer
  * laptop
  * mobile device - smartphone/tablet

Each of these has its specifics which the system derives from [Incidents](Incidents) (see https://github.com/mapto/sprks/blob/master/static/incidents/touchscreen_public.json for an example how this is specified).

Obviously this introduces great level of complexity (i.e. manipulation of 27 independent policies) that will most probably be overwhelming to a new user. One possible solution to overcome this is to have users select all contexts initially, and when this appears insufficient, allow for distinction of different contexts.

Part of the proposed solution was to allow for the selection of several policy contexts at the same time (use checkboxes, rather than option/radio buttons). This way any changes get applied to all selected policies.

## Policies
Described in detail in the [Policies](Policies) page. Policies get applied at the end of the month, but users are still allowed to change them continuously. The effect is that changes get accumulated in memory and applied at the end of the month.

## Issues
1. How can context management be visualized?
2. What gets visualized when the user selects two distinct contexts, but their policies are totally incompatible? Possible solutions are:
  1. One of the policies  - presumably the first one selected. In this way the user does not get a chance to see the other one.
  2. Overlap of both policies - i.e. elements that are common get visualized, for the remaining no option should be selected.
  3. Nothing - just not visualize current selection, and use the form as input, not providing the necessary feedback
  4. other?

3. What should get visualized when the user returns to a policy? The policy that is currently active or the last changes that were already made.