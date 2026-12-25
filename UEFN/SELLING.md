# Selling: in-island transactions
Fortnite 44.10. Checked by Claude and Gemini 2026-12-25. Written from Epic's sources only.

## Start here

1. Read Epic's developer rules first: the owner of the island must be 18 or older and in the Fortnite Developer Program.
2. Begin with the In-Island Transactions Device template, or the free Shop and Pass templates on Fab.
3. Import `/UnrealEngine.com/Marketplace`, not the older Fortnite module.
4. Give out items from `GetEntitlementsChangedEvent`, not from the result of the purchase call.
5. Load what the player already owns on every join.
6. Test with Store Debug Commands: no V-Bucks are taken in a debug session.
7. Avoid outfits, emotes, vehicles and prize wheels: they may not be sold.
8. Avoid pressure words such as "Buy now!" for players who may be under age.

## The parts

### [SELL-001] An entitlement is what the player owns
**Fact:** Subclass `entitlement` and set name, texts and icon. It can be lasting, used up, access to a paid area, or a random item.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-overview-in-fortnite, https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite
**API 44.10:** `entitlement` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-002] An offer is one item at one price
**Fact:** `entitlement_offer` joins one `EntitlementType` with a `Price`. The same entitlement can have several offers, for example a holiday price.
Not compiled yet:
```verse
seed_pack := class<concrete>(entitlement):
    var Name<override>:message = SeedName
    var Description<override>:message = SeedText
    var ShortDescription<override>:message = SeedShort
    var Icon<override>:texture = Textures.SeedIcon
    MaxCount<override>:int = 100
    Consumable<override>:logic = true
seed_offer := class<concrete>(entitlement_offer):
    EntitlementType<override>:concrete_subtype(entitlement) = seed_pack
    Price<override>:price_dimension = MakePriceVBucks(100.0)
```
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `entitlement_offer`, `EntitlementType`, `Price` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-003] A bundle holds offers, not entitlements
**Fact:** `bundle_offer` has `Offers`, a list of pairs of an offer and a count. Bundles may contain bundles, at most five levels deep.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `bundle_offer`, `Offers` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-004] The module is /UnrealEngine.com/Marketplace
**Fact:** The selling functions moved there. The names in `/Fortnite.com/Marketplace` still exist but are deprecated.
**Source:** Epic's Fortnite API files (44.10), https://dev.epicgames.com/documentation/en-us/fortnite/42-20-fortnite-ecosystem-updates-and-release-notes (42.20)
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-005] Icons must exist and should be a power of two
**Fact:** The code does not compile without a valid icon texture. Epic advises square pictures with a power of two as size.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite, https://dev.epicgames.com/documentation/fortnite/in-island-transactions-best-practices-and-debugging-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Limits

### [SELL-006] Prices run from 50 to 5000 V-Bucks in steps of 50
**Fact:** An offer outside of this range fails.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-overview-in-fortnite, https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-007] Texts have fixed lengths
**Fact:** Name 50 characters, description 500, short description 100.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-overview-in-fortnite, https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-008] A lasting item can be owned once
**Fact:** When `Consumable` is false, `MaxCount` must be 1. For consumables the limit is 10,000,000. The defaults are not consumable and 1.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite
**API 44.10:** `Consumable`, `MaxCount` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-009] One offer has at most 100 entitlements
**Fact:** The count in a bundle may not go above the `MaxCount` of the item, and an offer needs at least one entitlement.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite
**API 44.10:** `MaxCount` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

## Buying and owning

### [SELL-010] Open the shop with ShowOffersDialog
**Fact:** `ShowOffersDialog` shows Epic's own shop with the offers you give it. `BuyOffer` starts the purchase of one offer and returns true or false. Both wait, so call them with `spawn`.
Not compiled yet:
```verse
OnShopButton(Agent:agent):void =
    if (Player := player[Agent]):
        spawn{ShowOffersDialog(Player, array{seed_offer{}})}
```
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite, https://dev.epicgames.com/documentation/fortnite/in-island-transactions-best-practices-and-debugging-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `ShowOffersDialog`, `BuyOffer` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-011] Let the player choose to open the shop
**Fact:** Epic advises against opening the purchase window without a choice of the player.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-012] Give items when the entitlement changes
**Fact:** Subscribe to `GetEntitlementsChangedEvent` for the player and act on `Change`. Epic says not to use the result of `BuyOffer`, `GrantEntitlement` or `ConsumeEntitlement` for this. One Epic page writes GetEntitlementChangedEvent; the API files have the plural form.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `GetEntitlementsChangedEvent`, `Change`, `BuyOffer`, `GrantEntitlement`, `ConsumeEntitlement` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-013] Restore purchases on every join
**Fact:** `GetPurchasedEntitlements` returns what a player owns with the counts. Call it when a player joins and set up the game from it.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `GetPurchasedEntitlements` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-014] Used-up items must be consumed
**Fact:** Call `ConsumeEntitlement` when a player uses a consumable. Epic requires it, because support relies on the record.
**Source:** https://dev.epicgames.com/documentation/fortnite/guidelines-for-in-island-monetization-in-fortnite
**API 44.10:** `ConsumeEntitlement` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-015] Free gifts use GrantEntitlement
**Fact:** `GrantEntitlement` gives an entitlement without a purchase, with an optional count.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `GrantEntitlement` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-016] An object in the world can sell
**Fact:** `offer_interactable_component` starts an offer when a player interacts with the entity. It is a Scene Graph component, and Scene Graph is Beta.
**Source:** Epic's Fortnite API files (44.10)
**API 44.10:** `offer_interactable_component` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

## What may be sold

### [SELL-017] Some things may never be sold
**Fact:** Not allowed are outfits, emotes, cars, trucks and buses, anything that influences a prize wheel, and payments that give nothing back, such as a tip.
**Source:** https://dev.epicgames.com/documentation/fortnite/guidelines-for-in-island-monetization-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-018] Shop words of Fortnite are off limits
**Fact:** Do not use Item Shop terms such as Outfit, Wrap or Pickaxe, nor XP or Battle Pass. A player must never think that a purchase works outside your island.
**Source:** https://dev.epicgames.com/documentation/fortnite/guidelines-for-in-island-monetization-in-fortnite, https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-019] Say so when an item gives an advantage
**Fact:** Set `ConsequentialToGameplay` to true for every item with a meaningful advantage, direct or indirect. It is not needed when everyone can get the same advantage free at the same time.
**Source:** https://dev.epicgames.com/documentation/fortnite/guidelines-for-in-island-monetization-in-fortnite, https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite
**API 44.10:** `ConsequentialToGameplay` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-020] Paid areas and time limits must be declared
**Fact:** Set `PaidArea` for access behind a payment. A bonus for a limited time is allowed when the offer states how long it lasts.
**Source:** https://dev.epicgames.com/documentation/fortnite/guidelines-for-in-island-monetization-in-fortnite
**API 44.10:** `PaidArea` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-021] Random items need odds in numbers
**Fact:** Set `PaidRandomItem` to true and show the exact chance of each result before the purchase. This includes keys that can only open a random box.
**Source:** https://dev.epicgames.com/documentation/fortnite/guidelines-for-in-island-monetization-in-fortnite, https://dev.epicgames.com/documentation/fortnite/in-island-transactions-restrictions-in-fortnite
**API 44.10:** `PaidRandomItem` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

## Players and regions

### [SELL-022] Check random items per player
**Fact:** `RestrictPaidRandomItems[]` succeeds when the player may not buy random items. You must use it when paid items can be exchanged for a random one. Epic lists Singapore, Qatar, Australia, the Netherlands, Belgium, Brazil, and the United Kingdom for under 18.
**Do:** Hide the item when the call succeeds. Epic's sample confirms this direction.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-restrictions-in-fortnite, https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `RestrictPaidRandomItems` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-023] Check before any direct prompt to buy
**Fact:** `RestrictDirectPromptsToPurchase[]` succeeds when you may not prompt this player. It covers minors in many European countries and Canada.
Not compiled yet:
```verse
if (RestrictDirectPromptsToPurchase[Player]):
    ShowText("Available now")
else:
    ShowText("Buy now!")
```
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-restrictions-in-fortnite
**API 44.10:** `RestrictDirectPromptsToPurchase` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-024] You can add stricter rules for one offer
**Fact:** Override `GetMinPurchaseAge` on an offer to set an age by country, region and platform. It can only add limits, never lift Epic's own.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-restrictions-in-fortnite, Epic's Fortnite API files (44.10)
**API 44.10:** `GetMinPurchaseAge` found in `/UnrealEngine.com/Marketplace`
**Label:** official, not tested by us

### [SELL-025] Brazil has a rule for bundles
**Fact:** An item in a bundle should generally be on sale alone as well, unless there is a good commercial reason. Epic advises asking a lawyer.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-restrictions-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Testing and publishing

### [SELL-026] Debug sessions take no V-Bucks
**Fact:** Live Edit and private playtests are debug sessions. Nothing is charged, and all entitlements are removed at the end.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-best-practices-and-debugging-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-027] Store Debug Commands test the bad cases too
**Fact:** The debug menu can open a test shop, grant all or one, force removal, print what is owned, and make purchases always fail.
**Do:** Test at least: a purchase that fails, removal while the item is in use, and leaving and joining again.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-best-practices-and-debugging-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-028] The Entitlement Catalog shows what you defined
**Fact:** Open Tools > Entitlement Catalog in the editor. Offer errors at run time are in the Technical tab of the project in the Creator Portal.
**Source:** https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite, https://dev.epicgames.com/documentation/fortnite/in-island-transactions-best-practices-and-debugging-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-029] The age rating form must mention purchases
**Fact:** Tick Digital Purchases in the IARC form. An island with active entitlements and without this tick fails moderation.
**Do:** Comment out entitlements that you do not sell yet.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-overview-in-fortnite, https://dev.epicgames.com/documentation/fortnite/creating-items-and-offers-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-030] Stop selling 20 days before you take an island down
**Fact:** Otherwise the V-Bucks of the last 20 days go back to the players. An island that is down for more than 14 days falls under the same rule.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-overview-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-031] All sales are final
**Fact:** Players cannot return a purchase. You can ask for a bulk return in the Creator Portal, for up to 20 days back.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-overview-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-032] Developers get the full V-Bucks value until January 31, 2027
**Fact:** The page gives a share of 100 percent from January 9, 2026 to January 31, 2027, and 50 percent normally. Epic states that 100 percent of this value is about 74 percent of what players spend in stores.
**Source:** https://dev.epicgames.com/documentation/fortnite/in-island-transactions-overview-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

## Shop design

### [SELL-033] Put the best offer first and keep the list short
**Fact:** Players look for about three seconds. Epic advises removing weak offers when there are more than six to eight.
**Source:** https://dev.epicgames.com/documentation/fortnite/building-custom-ui-for-in-island-transactions-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-034] Show what the item does and whether it lasts
**Fact:** Name, function and single use or lasting should be clear, and the price should be visible without scrolling. Give feedback after the purchase.
**Source:** https://dev.epicgames.com/documentation/fortnite/building-custom-ui-for-in-island-transactions-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us

### [SELL-035] Change one thing at a time
**Fact:** Epic advises about two weeks of data per change, and watching sales together with how many players come back.
**Source:** https://dev.epicgames.com/documentation/fortnite/building-custom-ui-for-in-island-transactions-in-fortnite
**API 44.10:** not an API name
**Label:** official, not tested by us
