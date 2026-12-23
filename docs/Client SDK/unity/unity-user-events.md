---
title: Unity User Events
excerpt: Learn how to record user events with Unity Native SDK.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
# User Events

CleverTap records a user event whenever a user performs an action in your app. Events are tagged with a name and can optionally include key-value properties. These properties allow for segmentation, targeting, and personalized engagement.

For a complete implementation guide, refer to [Events](doc:events).

## Record Event

Use this method to track basic In-App actions, such as button clicks, screen views, or session starts, without any additional data.

```csharp
// Record a basic event with no associated properties
CleverTap.RecordEvent("ButtonClicked");
// Note: For SDK v2.4.2 or below, use CleverTapBinding instead.
```

## Record Event with Properties

Use this method to log additional context with the event, such as product details, user preferences, or campaign source.

```csharp
// Record an event with contextual event properties
Dictionary<string, object> props = new Dictionary<string, object>();
props.Add("ProductName", "Wireless Mouse");
props.Add("Category", "Electronics");
props.Add("Price", 29.99);

CleverTap.RecordEvent("ProductViewed", props);
```

If the same event is recorded multiple times with different values, CleverTap stores each event instance separately. This allows you to analyze trends or variations over time.

## Record a Purchase Event (Charged Event)

Use this method to track successful transactions. Include payment metadata (such as amount and currency) and a list of purchased items (including name, price, and quantity).

```c C#
// Record a charged event for a completed transaction
Dictionary<string, object> chargeDetails = new Dictionary<string, object>();
chargeDetails.Add("amount", 150.00);
chargeDetails.Add("currency", "USD");
chargeDetails.Add("payment_mode", "Credit Card");

Dictionary<string, object> item1 = new Dictionary<string, object>();
item1.Add("product_name", "Book");
item1.Add("price", 50.00);
item1.Add("quantity", 1);

Dictionary<string, object> item2 = new Dictionary<string, object>();
item2.Add("product_name", "Plant");
item2.Add("price", 100.00);
item2.Add("quantity", 2);

List<Dictionary<string, object>> items = new List<Dictionary<string, object>>();
items.Add(item1);
items.Add(item2);

CleverTap.RecordChargedEventWithDetailsAndItems(chargeDetails, items);
```

You can view recorded events in the CleverTap dashboard. Navigate to *Analytics* > *Events* to inspect event names, properties, and user counts.

## Game Events, Locale, and Native Display Attribution

Use these Unity SDK APIs to send gameplay and subscription events, control the locale CleverTap reports for a player, and attribute views and clicks on individual Native Display elements.

| To do this                                                  | Use                                                                                         |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Record gameplay events                                      | `CleverTapGameEvents` methods                                                               |
| Track the subscription lifecycle                            | `CleverTapGameEvents.RecordSubscriptionEvent()`                                             |
| Follow the player's in-game language                        | `SetLocale(string)`                                                                         |
| Attribute views and clicks per element                      | `RecordDisplayUnitElementViewedEventForID()`, `RecordDisplayUnitElementClickedEventForID()` |
| Refresh Native Display frequency-cap rules                  | `FetchNativeDisplayMeta()`                                                                  |
| Reference CleverTap's Editor scripts from your own assembly | `CleverTap.Editor` assembly definition                                                      |

## Record gameplay events

`CleverTapGameEvents` provides typed wrappers around `RecordEvent` for common gameplay event categories. Each method sends a fixed event name, which appears on the CleverTap dashboard under that name.

| Method                | Event name sent      |
| --------------------- | -------------------- |
| `RecordResourceEvent` | `GameEvent_Resource` |
| `RecordLevelEvent`    | `GameEvent_Level`    |
| `RecordGameEvent`     | `GameEvent_Design`   |
| `RecordAdEvent`       | `GameEvent_Ad`       |
| `RecordErrorEvent`    | `GameEvent_Error`    |

## Track subscription events

`CleverTapGameEvents.RecordSubscriptionEvent()` sends a subscription lifecycle event as `GameEvent_Subscription`. The SDK doesn't watch your store, so call it from your own store or IAP callbacks when the subscription state changes.

Pass one of these lifecycle states:

- `TrialStarted`
- `PaidConversion`
- `Renewed`
- `Cancelled`
- `BillingFailed`
- `Expired`
- `Restored`
- `Refunded`

Price, currency, and period are optional parameters.

## Follow the player's in-game language

`SetLocale(string)` overrides the locale CleverTap reports for the user, for example `"fr_FR"`. Call it when the player picks a language in your game, so campaigns follow that choice instead of the device language.

## Attribute Native Display views and clicks per element

Use per-element attribution when a Native Display unit contains several elements, such as the slides of a carousel.

| API                                           | What it does                                  |
| --------------------------------------------- | --------------------------------------------- |
| `RecordDisplayUnitElementViewedEventForID()`  | Records a view event for a specific element.  |
| `RecordDisplayUnitElementClickedEventForID()` | Records a click event for a specific element. |
| `GetDisplayUnitContentMetaData()`             | Returns the element's metadata dictionary.    |

To record an event for an element:

1. Call `GetDisplayUnitContentMetaData()` to get the element's metadata dictionary.
2. Pass that dictionary as the properties argument to `RecordDisplayUnitElementViewedEventForID()` when the element is viewed, or to `RecordDisplayUnitElementClickedEventForID()` when it is clicked.

### Record unit views for frequency caps

`RecordDisplayUnitViewedEventForID()` now counts toward Native Display frequency caps. Record one view each time the unit becomes visible to the user, including when the user scrolls back to it. Don't record a view on UI refreshes or rebinds while the unit stays on screen.

### Refresh frequency-cap rules

Call `FetchNativeDisplayMeta()` to request fresh Native Display frequency-cap rules mid-session.

## App-Launch In-App and personalized content

An App-Launch In-App can now wait up to 3 seconds for personalized (recommendations) content before it displays. This ensures only one In-App is shown on launch.

## Reference CleverTap Editor scripts from your assembly

The `CleverTap.Editor` assembly definition lets projects that organize code in assembly definitions reference CleverTap's Editor scripts, such as `CleverTapSettings`.

- `CleverTapSettings.settingsPath`, `CleverTapSettings.jsonPath`, and `CleverTapSettingsWindow.ITEM_NAME` are now `public`. Custom Editor build scripts can use them to load CleverTap settings from within their own assembly.
- The package declares its dependency on the built-in `com.unity.modules.unitywebrequest` module.

## Standalone and Editor builds

These APIs are only useful in a device build, so avoid relying on them when testing in the Editor or a standalone build.

| API                                           | Behavior on standalone and Editor builds |
| --------------------------------------------- | ---------------------------------------- |
| `SetLocale(string)`                           | No-op                                    |
| `FetchNativeDisplayMeta()`                    | No-op                                    |
| `RecordDisplayUnitElementViewedEventForID()`  | No effect                                |
| `RecordDisplayUnitElementClickedEventForID()` | No effect                                |
| `GetDisplayUnitContentMetaData()`             | Returns an empty dictionary              |

## Dependencies

The SDK uses [CleverTap Android SDK v8.5.0](https://github.com/CleverTap/clevertap-android-sdk/blob/master/docs/CTCORECHANGELOG.md).