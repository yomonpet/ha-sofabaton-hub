# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed
- Make the activity, control group and card editor pickers work with Home Assistant 2026.3 and later, where `ha-select` takes its choices from `options` and sends the picked value in the event detail.
- Keep the activity picked on the main card when other Home Assistant entities update; before, every update reset the pick to the running activity, or cleared it when none was running.

## [1.0.8] - 2026-10-16

### Changed
- Serialise every Hub exchange through a single session: key requests, activity commands and health checks can no longer overlap on the single-threaded Hub, and a settle delay follows each exchange.
- Probe the Hub quickly while its state is unknown or unconfirmed, and keep probing quickly for two minutes after an explicit refresh, so a Hub that was just powered on is reported online within seconds instead of after a full interval.
- Verify broker-side MQTT subscriptions at startup and again after re-subscribing; setup defers with a clear error when the broker link is unusable.

### Fixed
- Ignore broker-retained (cached) messages when deciding whether the Hub is reachable, so a Hub that was power cycled no longer looks online.
- Count a live message as proof of reachability even when its payload is dropped as a duplicate, so a Hub that comes back is picked up without reloading the integration.
- Report the Hub offline after a single unanswered manual refresh, and rebuild the MQTT subscriptions when that check fails.
- Stop the main card from requesting Hub data on every mount; it required device data that is disabled.

## [1.0.7] - 2026-10-15

### Changed
- Run Hub health checks every five minutes and restart the timer after manual data requests.
- Refresh the Lovelace card styles and align the detail dialog content.

### Fixed
- Show Hub offline status after consecutive unanswered health checks.
- Prevent the main card from clipping the activity dropdown menu.

## [1.0.6] - 2026-10-12

### Fixed
- Verify broker-side MQTT subscriptions with a retained loopback barrier before requesting initial Hub data, preventing intermittent startup timeouts.
- Delay coordinator message handling until MQTT response subscriptions are confirmed active.

---

## [1.0.5] - 2026-08-20

### Fixed
- Subscribe to MQTT response topics before requesting initial Hub data, preventing activity-list timeouts after Home Assistant restarts.
- Unsubscribe MQTT callbacks when unloading the integration to prevent duplicate message handling after reloads.
- Fixed diagnostics downloads failing when accessing the stored coordinator.

---

## [1.0.4] - 2025-11-20

### Changed
- Updated HACS installation instructions (no need to add custom repository)
- Simplified installation flow for new users
- Updated both English and Chinese documentation

### Fixed
- Synced manifest.json version number with latest release

---

## [1.0.3] - 2025-11-03

### Fixed
- Removed invalid fields from hacs.json (iot_class, homeassistant)
- Fixed manifest.json field ordering for HACS validation

---

## [1.0.2] - 2025-11-03

### Added
- Switch entity platform for activity control
- Comprehensive automation examples in README
- FAQ section about physical key press detection
- Helper button automation examples

### Changed
- Updated manifest.json repository URLs
- Improved README structure
- Enhanced documentation clarity

### Fixed
- Repository URL consistency across all files

---

## [1.0.1] - 2025-10-14

### Added
- Integration icons (icon.png, icon@2x.png)
- Logo files (logo.png, logo@2x.png)

### Changed
- Configured integration_type: device in manifest
- Set entity icon to mdi:remote

---

## [1.0.0] - 2025-10-14

### Added
- Initial release of Sofabaton Hub integration for Home Assistant
- MQTT-based communication with Sofabaton Hub
- Remote entity for controlling activities
- Configuration flow with UI-based setup
- Zeroconf auto-discovery support
- Custom Lovelace cards for enhanced UI
  - Main card for activity control
  - Detail card for key management
- Support for activities, assigned keys, macro keys, and favorite keys
- Real-time status updates via MQTT
- Diagnostics support for troubleshooting
- English and Chinese (Simplified) translations
- Comprehensive test suite with 85%+ coverage
- Full documentation and guides

### Features
- **Activity Control**: Turn on/off activities, switch between activities
- **Key Management**: View and send assigned keys, macro keys, and favorite keys
- **Real-time Updates**: Instant status updates via MQTT push
- **Auto-discovery**: Automatic discovery via Zeroconf
- **Custom UI**: Beautiful custom Lovelace cards
- **Diagnostics**: Built-in diagnostics for easy troubleshooting
- **Multi-language**: Support for English and Chinese

### Technical
- Python 3.9+ type annotations
- Home Assistant Core compliance
- 85%+ test coverage with 52 test cases
- Comprehensive error handling
- Sensitive data redaction in diagnostics
- Quality Scale Silver level support

### Documentation
- README with installation and configuration guide
- Quick start guide
- Lovelace card configuration guide
- Testing guide
- Contributing guide
- Publishing guide

---

## Future Plans

### [1.1.0] - Planned
- [ ] Add support for more device types
- [ ] Improve error messages
- [ ] Add more customization options
- [ ] Performance optimizations

### [2.0.0] - Planned
- [ ] Submit to Home Assistant Core
- [ ] Add support for scenes
- [ ] Add support for automations
- [ ] Enhanced UI features

---

## Links

- [GitHub Repository](https://github.com/yomonpet/ha-sofabaton-hub)
- [Issue Tracker](https://github.com/yomonpet/ha-sofabaton-hub/issues)
- [Home Assistant Community](https://community.home-assistant.io/)

---

## Support

If you find this integration useful, please consider:
- ⭐ Starring the repository
- 🐛 Reporting bugs
- 💡 Suggesting features
- 📖 Improving documentation
- 🤝 Contributing code

Thank you for using Sofabaton Hub integration! 🚀

