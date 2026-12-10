⚠️ This SDK is under development and not yet officially supported.

---

# Reepay Checkout Demo

This Kotlin app demonstrates how to build a checkout flow with the Reepay Checkout Sheet SDK for Android.

## Getting Started

### Option 1: Load CheckoutSheet dependency through Jitpack

JitPack is configured by default in [settings.gradle.kts](settings.gradle.kts). Run the project with the SDK version already declared in [ReepayCheckoutSheetDemo/build.gradle.kts](ReepayCheckoutSheetDemo/build.gradle.kts). To use a different SDK release, change the version on that dependency.

### Option 2: Load CheckoutSheet manually

Clone https://github.com/reepay/reepay-android-checkout-sheet to your computer

Copy the absolute path to the repository

In `settings.gradle.kts`, uncomment the lines and insert the correct path to the repository:
```
include(":checkout")
project(":checkout").projectDir = file("/PATH/TO/reepay-android-checkout-sheet/checkout")
```

Uncomment the dependency in `build.gradle.kts`
```
implementation(project(":checkout"))
```

## Payment app returns

Set `session_data.alternative_return_url` to `com.reepay.checkoutsheetdemo://checkout-return` when creating a session for this demo. Sessions for older builds use the `reepaydemoapp` scheme.
