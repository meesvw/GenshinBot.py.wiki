In the new version of GenshinBot.py we've implemented the usage of Class objects for users and their travelers. On this page we will explain the usage if you want to modify or make your own version.

## class User:
| Function | Description | Usage | Output |
| --- | --- | --- | --- |
| stats | Returns user stats such as XP, adventure rank, location and current traveler | User.stats() | returns dict |
| currencies | Returns user currencies | User.currencies() | returns dict |
| currency_get | Returns specific user currency | User.currency_get("mora") | returns dict |
| currency_add | Adds currency to user | User.currency_add("mora", 100) | returns None, "currency unknown", True |
| currency_update | Updates currency for user, can be negative or positive | User.currency_update("mora", 100) | returns None, "currency unknown", True, False |
| inventory | Returns user inventory | User.inventory() | returns dict |
| inventory_get | Returns specific inventory | User.inventory_get("food") | returns dict |
| inventory_add(Not added yet) | - | - | returns None, True, False |
| travelers | Returns the user travelers | User.travelers() | returns dict |
| travelers_get | Returns specific user traveler | User.traveler_get("traveler") | returns dict |
| traveler_current | Returns the user current equipped traveler | User.traveler_current() | returns string |
| traveler_add | Adds traveler to user | User.traveler_add("amber") | returns True, False, None |
| traveler_set | Sets user current equipped traveler | User.traveler_set("amber") | returns None, False, True, "traveler equipped", "traveler unknown" |

### Difference `currency_add` `currency_update`
`currency_update` checks if the user has the equivalant currency to perform an action. While `currency_add` will always perform the add or subtract.

## class Traveler:
| Function | Description | Usage | Output |
| --- | --- | --- | --- |
| picture | Returns traveler thumbnail link | Traveler.picture() | returns string |
| stats | Returns traveler stats from user | Traveler.stats() | returns dict |
| add_exp | Adds EXP to traveler | Traveler.add_exp(100) | returns True, False, None |
| add_ap | Adds ascension phase level to traveler | Traveler.add_ap() | returns True, False |