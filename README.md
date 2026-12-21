# embedded-profiling

Solution to profiling the runtime of functions in embedded, `no-std` environments.
[Documentation](https://docs.rs/embedded-profiling/)

## Minimum Supported Rust Version (MSRV)

This crate is guaranteed to compile on stable Rust 1.88 and up. It might compile with older versions but that may change in any new patch release.

## Examples

### Prerequisites
* Install the cross compile toolchain `rustup target add thumbv7em-none-eabihf`
* Install [cargo-hf2 the hf2 bootloader flasher tool](https://crates.io/crates/cargo-hf2) however your platform requires

### Uploading an example

* Check out the repository for examples
* Be in the examples directory `cd embedded-profiling-examples`
* Put your device in bootloader mode usually by hitting the reset button twice
* Build and upload in one step
```sh
$ cargo hf2 --release --bin delay_usb_systick --features="usb extended"
    Finished `release` profile [optimized + debuginfo] target(s) in 0.70s
    Searching for a connected device with known vid/pid pair.
    Trying  Ok(Some("Adafruit Industries")) Ok(Some("Feather M4 Express"))
    Flashing "/PATH/TO/embedded-profiling/target/thumbv7em-none-eabihf/release/delay_usb_systick"
    Finished in 1.352s
$
```

### USB Examples

After flashing, on macOS you can find which serial port to use with:

```sh
$ ls -1 /dev/cu.*
# (...)
/dev/cu.usbmodem2041401
```

then you can connect to the serial port with:
```sh
$ screen /dev/cu.usbmodem2041401
```

after the session starts, hit enter a few times. The LED should start blinking faster and you should see on the terminal output like the following:

```
<EPSS profile_target: 265383 us>
<EPSS profile_target: 265283 us>
<EPSS profile_target: 265276 us>
...
```

When finished, type `ctrl+a` then `ctrl+d` to end the session.

## License

This code is licensed under either of:

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  http://www.apache.org/licenses/LICENSE-2.0)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or http://opensource.org/licenses/MIT)

at your option.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the
work by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any
additional terms or conditions.
