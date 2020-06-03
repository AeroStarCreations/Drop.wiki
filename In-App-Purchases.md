### Important links
[Solar2D documentation](https://docs.coronalabs.com/guide/monetization/IAP/index.html)

***

### Notes
Purchases can be made from 2 locations:
1) Store scene
2) Game over scene when the user has 0 lives

***

| Name | Description | Identifier | Price |
| ---- | ----------- | ---------- | ----- |
| Remove Ads  | Permanently remove ads from Drop and receive bonus items | `com.aerostarcreations.drop.RemoveAds` | $1.99 |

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