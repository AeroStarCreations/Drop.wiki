### Important links
[Solar2D documentation](https://docs.coronalabs.com/guide/monetization/IAP/index.html)

[Testing on iOS](https://forums.solar2d.com/t/quick-question-about-using-test-flight-and-testing-iaps/344959)

***

### Notes
Purchases can be made from 2 locations:
1) Store scene
2) Game over scene when the user has 0 lives

***

| Name | Description | Identifier | Price |
| ---- | ----------- | ---------- | ----- |
| Remove Ads  | Permanently remove ads from Drop and receive 2 lives and 2 shields | `com.aerostarcreations.drop.adsbundle` | $2.99 |
| Shield 1 | Receive 2 shields | `com.aerostarcreations.drop.shield1` | $0.99 |
| Life 1 | Receive 2 lives | `com.aerostarcreations.drop.life1` | $0.99 |
| Shield 5 | Receive 11 shields | `com.aerostarcreations.drop.shield5` | $4.99 |
| Life 5 | Receive 11 lives | `com.aerostarcreations.drop.life5` | $4.99 |
| Shield 10 | Receive 23 shields | `com.aerostarcreations.drop.shield10` | $9.99 |
| Life 10 | Receive 23 lives | `com.aerostarcreations.drop.life10` | $9.99 |
| Shield 20 | Receive 48 shields | `com.aerostarcreations.drop.shield20` | $19.99 |
| Life 20 | Receive 48 lives | `com.aerostarcreations.drop.life20` | $19.99 |
| Shield 50 | Receive 125 shields | `com.aerostarcreations.drop.shield50` | $49.99 |
| Life 50 | Receive 125 lives | `com.aerostarcreations.drop.life50` | $49.99 |
| Shield 100 | Receive 260 shields | `com.aerostarcreations.drop.shield100` | $99.99 |
| Life 100 | Receive 260 lives | `com.aerostarcreations.drop.life100` | $99.99 |

***

### Workflow
1) click purchase
2) begin Google/Apple transaction
3) grant purchase in PlayFab
4) complete Google/Apple transaction

***

### Reminders
* Check if IAP's are enabled on the device
* Implement logic for restoring purchase
* Maintain identical product identifiers across all stores and code

### Future Work
* Consider using the [Badger plugin](http://happymongoosegames.co.uk/iapbadger.php)