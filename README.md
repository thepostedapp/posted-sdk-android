# posted-sdk for Android

`com.postedapp:posted-sdk` reports app installs to Posted. Posted attributes each install to your ad campaign and reports the conversion to the ad network.

The SDK has two functions. Call them on every app launch; each one sends its report once per install.

- `Posted.reportInstall()` reports the install.
- `Posted.setPurchasesUserId()` is optional. It links the install to a RevenueCat or Superwall user, so purchases can be credited to your campaigns. The purchases themselves come from a webhook (see [Purchases](#purchases)).

The SDK does not report signups or other in-app events.

- [Requirements](#requirements)
- [Get your app ID and API key](#get-your-app-id-and-api-key)
- [1. Install](#1-install)
- [2. Report the install](#2-report-the-install)
- [3. Verify the integration](#3-verify-the-integration)
- [Purchases](#purchases)
- [Configuration](#configuration)
- [Privacy](#privacy)
- [Troubleshooting](#troubleshooting)
- [Support](#support)

## Requirements

- Android 5.0+ (API 21)
- Kotlin or Java. The SDK uses Kotlin coroutines internally; your app doesn't need them.

## Get your app ID and API key

Both come from your campaign in the [Posted dashboard](https://app.postedapp.com).

1. Open the campaign that promotes your app and click **Set up conversion tracking**. The campaign has to be active or paused, and link to Google Play.
2. Click **Start tracking**, then **Copy instructions**. The copied text contains your **app ID** (`app_…`) and an **API key**.

Pass these as `appId` and `apiKey` in `PostedConfig`. One API key works for all apps in your account.

To see your keys again, or to create or delete one, open [Settings](https://app.postedapp.com/dashboard/settings) and choose **Conversion tracking API keys**. Only the brand admin can create and delete keys. Deleting a key stops every app that uses it, so release your app with a new key before you delete the old one.

## 1. Install

The SDK is on Maven Central. In your app module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.postedapp:posted-sdk:4.1.1")
}
```

Or with a version catalog, in `gradle/libs.versions.toml`:

```toml
[libraries]
posted-sdk = { module = "com.postedapp:posted-sdk", version = "4.1.1" }
```

Always pin the version. Older `3.0.0` and `4.0.0` artifacts with a different API remain on Maven Central; use `4.0.1` or newer.

The SDK declares the `INTERNET` permission itself. No other setup is needed.

## 2. Report the install

Call `reportInstall()` once per launch, as early as possible: in `Application.onCreate()`.

```kotlin
import com.postedapp.posted.Posted
import com.postedapp.posted.PostedConfig

class App : Application() {
    override fun onCreate() {
        super.onCreate()
        Posted.reportInstall(
            this,
            PostedConfig(
                apiKey = "<YOUR_API_KEY>",
                appId = "<YOUR_APP_ID>",
            ),
        )
    }
}
```

From Java:

```java
Posted.reportInstall(this, new PostedConfig.Builder("<YOUR_API_KEY>", "<YOUR_APP_ID>").build());
```

It returns immediately and runs in the background. It never throws, and it doesn't block app startup. If you need to know when it has finished, for example in a test, use the suspending `Posted.reportInstallAndAwait(context, config)` instead.

## 3. Verify the integration

1. Use a **real device** and a build installed from Google Play (internal testing is fine). Emulators are not a reliable test.
2. Run the app with a **fresh install**. Uninstalling clears the SDK's storage, so a reinstall reports again.
3. Watch Logcat, filtered by the `PostedApiClient` tag. On success you'll see `Install reported`. On failure, a line starting with `[Posted:INSTALL_ERROR]` (see [Troubleshooting](#troubleshooting)).

`Install reported` means Posted received the install. It doesn't mean the install was matched to an ad.

**Before release:** a debug build proves that your app ID and API key work, but it doesn't switch the campaign to counting installs. That happens after the first install from Google Play. Google Play test tracks count too: an internal testing install can switch the campaign before your public release.

**To test attribution**, once the campaign counts installs: open the campaign's own link on the test device, install the app from there, and open it within a few minutes on the same network. Installs from people who didn't use a campaign link are reported but not attributed.

## Purchases

If your app sells through RevenueCat or Superwall, Posted can credit purchases to your campaigns. This needs `com.postedapp:posted-sdk` 4.1.1 or newer, and two steps. Without both, no purchases are counted.

### 1. Pass the user ID

Pass the RevenueCat or Superwall user ID to Posted after the purchases SDK is configured.

```kotlin
Purchases.configure(PurchasesConfiguration.Builder(this, "<REVENUECAT_API_KEY>").build())

Posted.setPurchasesUserId(this, config, Purchases.sharedInstance.appUserID)
```

With Superwall, pass `Superwall.instance.userId` instead.

Call it on every launch. The ID is sent once per install. It returns immediately and never throws; the suspending variant is `Posted.setPurchasesUserIdAndAwait(context, config, id)`.

### 2. Add the webhook

Add a Posted webhook in the RevenueCat or Superwall dashboard. Keep any webhook you already have. The exact URL and header are in the setup instructions you copy from a campaign that counts **Purchases**. If the dashboard doesn't offer Purchases, ask your Posted contact to turn it on.

Posted counts a person's first purchase, or their free trial if the campaign counts trials. Sandbox purchases, and purchases from installs that weren't matched to a campaign click, are not counted.

## Configuration

```kotlin
Posted.reportInstall(context: Context, config: PostedConfig)
```

| Field     | Type            | Required | Description                                                    |
| --------- | --------------- | -------- | -------------------------------------------------------------- |
| `apiKey`  | `String`        | Yes      | API key from your campaign's setup instructions.               |
| `appId`   | `String`        | Yes      | App ID from your campaign's setup instructions.                |
| `storage` | `PostedStorage` | No       | Persistent key-value storage. Defaults to `SharedPreferences`. |

### Custom storage

Pass any storage that persists across launches, for example MMKV, DataStore or EncryptedSharedPreferences.

```kotlin
interface PostedStorage {
    suspend fun getItem(key: String): String?
    suspend fun setItem(key: String, value: String)
}
```

The SDK stores three keys, all prefixed with `Posted_`: the "install reported" flag, the "Purchases user reported" flag and a device ID. If storage is cleared, the install is reported again.

## Privacy

The SDK does not use the Android advertising ID and does not read the clipboard.

## Troubleshooting

All SDK logs use the `Posted` and `PostedApiClient` tags in Logcat.

| Log line                                                        | Meaning                                                                                            |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `Install reported`                                              | Success. Nothing more is sent for this install.                                                    |
| `[Posted:INSTALL_ERROR] Failed to report install: 401`          | Wrong `apiKey` or `appId`. Compare both with your campaign's setup instructions.                   |
| `[Posted:INSTALL_ERROR] Failed to report install: 4xx/5xx`      | The backend rejected the report. The SDK retries on the next launch.                               |
| `[Posted:INSTALL_ERROR] Error reporting install`                | No network. The SDK retries on the next launch.                                                    |
| `[Posted:INSTALL_ERROR] apiKey or appId is missing`             | `PostedConfig` has a blank credential. Nothing is sent.                                            |
| `[Posted:PURCHASES_ERROR] Failed to report purchases user: 404` | Posted has no record of this install. Test with a fresh install.                                   |
| `[Posted:PURCHASES_ERROR] …` (anything else)                    | The purchases user was not sent. Check the API key and app ID. The SDK retries on the next launch. |
| Nothing logged                                                  | The install was already reported on an earlier launch. Uninstall and reinstall to report again.    |

## Example app

See [examples/example](examples/example/README.md) for a minimal project that calls `reportInstall` on launch.

## Support

Found a bug or have a question? [Open an issue](https://github.com/thepostedapp/posted-sdk-android/issues).
