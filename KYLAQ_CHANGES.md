# Kylaq Connect v1.0 development changes

- Separate Android application ID (`com.carobd.kylaq`), allowing coexistence with the original app.
- Added default 2025 Kylaq 1.0 TSI automatic profile with 45 L tank. No unverified VIN/calibration matching.
- First Android Auto page limited to four gauges; remaining gauges accessible via **More** (currently displays the next four; last tile may require a later page). This addresses observed clipping but is not device-tested.
- Guarded overlapping dashboard refresh workers and logged refresh exceptions.
- Kept OBD communication unchanged. No additional ECU diagnostic commands.
- **Known limitations:** Android Auto host may impose other layout constraints; real device test needed. Fuel consumption and fuel level estimates must be calibrated. Existing stored car profile selections can override the new default.
- Debug APK is development-signed and should not be considered security-audited.
