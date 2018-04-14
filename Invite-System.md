# The Invite System

The current invite system is very inflexible and confusing. It is way too complex for what it could be and needs refinement. In this thread I'll go over how it currently works and what needs to be changed to make it more understandable.

## Current flow

* Only the party leader can invite others whilst in a mission, even if it's set to public. For others trying to join through the friends list, they can only join the party leader, all other member's games are listed as `Private`.
* You get a popup that says `XXX has invited you! [OPEN]`
* Clicking `OPEN` opens the `Party Finder` UI
* This UI is separated into two parts, `Party Invites` and `Friends`, when you have a pending party invite, the name of the person is duplicated from `Friends` to `Party Invites` list.
* Clicking on the name of the person in the `Friends` section does not offer a [JOIN] button, you HAVE to click on the same person's name in the `Party Invites`section to get this button to show up.
* Clicking on the [INVITE] button does not decline the invite of the other person so both are still pending.

## Proposed flow

* If the party leader's group is set to public, everyone from either members' friends lists should be able to join via them.
* You get a popup that says `XXX has invited you to $ACTIVITY|his group! [ACCEPT] [DECLINE] [MORE INFO]`
* When the game is minimized/in the background, the Windows task bar flashes the Fortnite icon to bring attention to it.
* Clicking [JOIN] directly takes you to the `Map` screen and joins the group.
* Clicking [DECLINE] closes the popup and does nothing else for the invited player but notifies the inviting person that his invite was declined.
* Clicking [MORE INFO] opens the `Party Finder` UI, showing one list of your friends that are currently playing the game, displaying a `!` next to the name of the player that has invited you, giving you access to the full information of the mission he is currently running.
* When you click on the player that has the `!` next to his name, you get the option to [JOIN], [DECLINE] or [INVITE] him yourself.
* Clicking `INVITE` declines the invitation of the other player so there are no two pending actions that might end up in confusion.
