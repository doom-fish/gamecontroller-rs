# gamecontroller

Safe Rust bindings for Apple's [GameController](https://developer.apple.com/documentation/gamecontroller) framework on macOS.

Version `0.10.0` uses binary C records for every snapshot.
The safe snapshot and controller handle APIs stay the same.
The coverage audit counts top-level symbols, not methods. See [`COVERAGE.md`](COVERAGE.md).

## Installation

```toml
[dependencies]
gamecontroller = "0.10"
```

## Requirements

- macOS 12.0 or newer. Slope-feedback triggers report unavailable before macOS 12.3. Racing-wheel queries return an empty list before macOS 13.0.
- `input_names::LEFT_SIDE_BUTTON` / `RIGHT_SIDE_BUTTON` are reported by macOS 26.4 and newer; `input_names::side_buttons_available()` checks the running system.
- Connection notifications, discovery completion and controller input handlers run on the main queue, so the app needs a running main run loop to receive them.

Build an `x86_64` macOS binary with a deployment target of macOS 12.0 or later. Rust builds
`x86_64` macOS binaries for macOS 10.12 by default. With that target, the binary loads the Swift runtime
through `@rpath` and stops at launch with an error such as
`Library not loaded: @rpath/libswiftCore.dylib`. Set `MACOSX_DEPLOYMENT_TARGET=12.0` in the
environment, or set it for the project in `.cargo/config.toml`:

```toml
[env]
MACOSX_DEPLOYMENT_TARGET = "12.0"
```

Cargo does not link the binary again when only this variable changes, so run `cargo clean`
after you set it.

## Quick start

```rust,no_run
use gamecontroller::prelude::*;

fn main() -> Result<(), GameControllerError> {
    for controller in connected_controller_details()? {
        println!(
            "{} ({}) current={} buttons={}",
            controller.vendor_name,
            controller.product_category,
            controller.is_current,
            controller
                .physical_input
                .as_ref()
                .map_or(0, |profile| profile.buttons.len())
        );

        if let Some(extended) = &controller.extended_gamepad {
            println!(
                "  A={} B={} LT={:.2} RT={:.2}",
                extended.button_a.pressed,
                extended.button_b.pressed,
                extended.left_trigger.value,
                extended.right_trigger.value
            );
        }

        if let Some(input) = &controller.input {
            println!(
                "  live_input buttons={} changed_known={}",
                input.live.button_count,
                input.next.as_ref().is_some_and(|next| next.changed_aliases_known)
            );
        }
    }
    Ok(())
}
```

## Surface highlights

- `connected_controllers()` for lightweight polling snapshots.
- `connected_controller_details()` / `current_controller_snapshot()` for detailed controller and profile snapshots.
- `current_controller_input_snapshot()` for `GCController.input` / `GCControllerLiveInput` / `GCControllerInputState` capture data.
- `current_controller_input_source()` for direct `GCDevicePhysicalInput` live/captured/queued-diff snapshots.
- `current_controller_elements()` / `current_controller_physical_input_elements()` for legacy `GCControllerElement` metadata plus generic physical-input/source/extents snapshots.
- `connected_devices_snapshot()` for generic `GCDevice` metadata across controllers, keyboard, mouse, and racing wheels.
- `key_codes`, `key_names`, `input_names`, `haptics_localities`, and `product_categories` modules for the audited `GCKeyCode*`, `GCKey*`, `GCInput*`, haptics-locality, and product-category constants.
- `keyboard_snapshot()` / `mouse_snapshot()` for richer `GCKeyboard` / `GCMouse` snapshots.
- `connected_racing_wheels()` for macOS-only `GCRacingWheel` metadata + captured input when already acquired.
- `event_view_controller_snapshot()` for `GCEventViewController` defaults.
- `first_controller_battery()` / `first_controller_light()` / `first_controller_haptics()` for typed device-side snapshots.
- `ControllerHandle::all()` / `current()` / `first()` / `first_dualsense()` return handles to specific controllers with `set_light()`, `set_player_index()`, `battery_level()`, `rumble()` and `set_dualsense_trigger()` (a typed `DualSenseTriggerEffect`).
- `ControllerHandle::extended_gamepad_state()` reads all buttons, triggers, thumbsticks and thumbstick buttons of one controller without JSON. Handles are equal, and hash equally, when they refer to the same controller.
- `set_first_controller_light_color()` plus `set_first_controller_light()` for `GCColor` / `GCDeviceLight` mutation on the first controller.
- `rumble_first_controller_with_locality()` plus `DeviceHapticsDetails::supported_locality_constants()` for typed haptics locality coverage.
- `watch_connections()`, `watch_current_controller()`, `watch_keyboard_connections()`, `watch_mouse_connections()`, `watch_mouse_current()`, `watch_racing_wheel_connections()`, and `watch_controller_customizations()` for notification coverage.
- `should_monitor_background_events()` / `set_should_monitor_background_events()`.
- `start_wireless_controller_discovery()`, `stop_wireless_controller_discovery()`, and `async_api::start_wireless_controller_discovery()`.
- `dualsense_trigger_*` helpers (Apple's feedback, weapon, vibration and slope modes on the first `DualSense`) plus `dualsense_trigger_feedback_resistive_strengths()` / `dualsense_trigger_vibration_amplitudes()` for raw adaptive-trigger array helpers.

## Async API

Enable the `async` feature to await wireless discovery without wiring a callback, or to receive connection, gamepad, keyboard, mouse, motion and micro-gamepad events as bounded async streams:

```toml
[dependencies]
gamecontroller = { version = "0.10", features = ["async"] }
```

```rust,no_run
#[cfg(feature = "async")]
async fn example() -> Result<(), gamecontroller::GameControllerError> {
    gamecontroller::async_api::start_wireless_controller_discovery().await?;
    Ok(())
}
```

## Examples

- `cargo run --example 01_list_controllers`
- `cargo run --example 02_poll_state`
- `cargo run --example 03_smoke_surface`
- `cargo run --example 04_device_snapshots`
- `cargo run --example 05_input_surface`

## Notes

- The Swift bridge imports `GameControllerABI.h`. The Rust bridge uses matching `#[repr(C)]` records.
- Strings and arrays use a pointer and a length. Optional fields use nullable pointers. Enum fields use integer tags.
- Swift owns each snapshot arena. Rust copies its fields and releases the arena with `gc_snapshot_free`, also after an error.
- The raw snapshot functions replace the former JSON functions. `GameControllerError::InvalidBridgeData` replaces the JSON error variant.
- The crate has no serialization dependency. Snapshot fields retain their existing Rust types.
- Wireless-discovery completion callbacks and connection notifications fire on the main run loop.
- `gamepad` support is included for completeness even though Apple prefers `extendedGamepad`.
- The crate is snapshot-first. The async streams are the only code that installs `valueChangedHandler`, `keyChangedHandler` and the mouse handlers. They share one handler per device: several streams can subscribe at once, a handler the app installed earlier keeps being called, and it is restored when the last stream is dropped. Handler-queue mutation and exclusive `GCRacingWheel` acquisition are not wrapped.
- Dropping a watcher or stream stops its callbacks before `drop` returns; the closure or sender is freed once Swift has released it.
- `GCRemote` is not present in the macOS SDK headers inspected for this release and is documented as skipped in [`COVERAGE.md`](COVERAGE.md).

## License

Licensed under either of [Apache-2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT) at your option.
