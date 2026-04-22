# Audit and Optimization TODO list

Based on a preliminary dependency audit, the following modules or kits need optimization:

## Priority 1: Auth Services & Identity
- **feature_authservice**: Dependencies are lagging (`com.huawei.hms:hwid:6.1.0.302` vs current `6.12.0.300`). Deprecated HuaweiIdAuthManager usage likely present and requires migration to `AccountAuthManager`.
- **feature_identitykit**: Uses `identity:6.13.0.300`. It needs checking for consistency with best practices regarding user data protection.

## Priority 2: Analytics, DTM, & Crash
- **feature_analyticskit**: Uses `com.huawei.hms:hianalytics:6.9.0.302` vs `6.12.0.300`.
- **feature_dynamictagmanager**: Verify versions and event logging patterns.
- **feature_crashservice**: `agconnect-crash` version `1.9.1.301` is relatively old compared to the latest AGC updates.

## Priority 3: Maps, Location, & Site
- **feature_navikit / feature_location / feature_maps**: These kits are prone to signature changes around background location permissions and FusedLocationProviderClient methods over the last 2 years (e.g., changes introduced in Location Kit 6.x).

## Priority 4: AGConnect Integrations
- Modules like `feature_clouddb`, `feature_cloudfunctions`, `feature_cloudstorage` and `feature_appmessaging` are on AGConnect 1.9.1.x versions. Given the AGCP plugin is on 1.6.0.300, a synchronized upgrade for all AGConnect libraries to their latest stable 1.9+ versions should be planned, while bumping the plugin in `build.gradle`.

## Notes
- Reviewing `com.huawei.hms` and `com.huawei.agconnect` dependency consistency across the `app` module and individual feature modules is needed, as there are scattered fragmented versions (e.g., `ads-lite:13.4.62.302` vs `ads-lite:13.4.54.300`).
