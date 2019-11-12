# Gameplay

## Selecting a territory

Selection of a territory happens on a left click on said territory. When that happens, information is displayed on said territory.

## Buying

If the territory selected is not the current player's, an option to buy it is presented.

### If the owner is an AI
A random value is calculated, biased with multiple factors that may affect the value of said territory. That price is shown to the player, that may accept the deal or not.

### If the owner is a Player

The current player places an offer. On the territory's owner next turn, that player will receive a notification. He then may accept whether or not he accepts the offer.

## Conquest

### Giving the order to attack

If the player selected a territory that he owns, then a right click on an ennemy territory will give the order for (currently, may change in the future) all troops available on said territory to attack. Each territory loses max(troops defending, troops sent on attack).

### Determining the winner

If the defending troops are reduced to zero and there are still troops available on attack, then the territory changes ownership towards the current player.

### Reinforcements

A player may instead right click on one of his own territories. This does not create an attack order, instead, (currently, same as above, may change in the future) all troops available join the available troops of the target territory.

### Features We Would Have Liked To Add

If we had enough time to code it, on right click, a preview of the troops' movement would be shown. The player then may cancel it, fine tune the amount of troops to send, and/or accept it.

[[back to home | Home]]