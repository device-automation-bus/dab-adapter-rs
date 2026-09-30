# DAB <==> RDK Adapter #

This software is a RUST application that enables compatibility with [DAB 2.1 specification](https://getdab.org/) to devices based on [Reference Design Kit (RDK)](https://rdkcentral.com/).
The DAB <-> RDK adapter can be executed both on the RDK device or using an external PC.

## Building ##

## For Development/Testing - Option 1: Build on a PC and execute on a RDK device ##

Use [the cross tool](https://github.com/cross-rs/cross) to build `dab-adapter` for the target architecture.

In a PC, install cross:

```
$ cargo install cross
```

Build the application targeting the `armv7-unknown-linux-gnueabihf` architecture:

```
$ cross build --target armv7-unknown-linux-gnueabihf --release
```

The binary application will be the `target/armv7-unknown-linux-gnueabihf/release/dab-adapter` file.

### Deploying to the RDK device ###

First, check if the ssh connection:

```
$ ssh root@<rdk-device-ip> pwd
Simple dropbear SSH Service. Welcome to amlogic_accelerator...
/home/root
```

After this copy the binary to the device:

```
$ scp target/armv7-unknown-linux-gnueabihf/release/dab-adapter root@<rdk-device-ip>:/usr/bin/
```

Set the correct permissions and restart the service:

```
$ ssh root@<rdk-device-ip> "chmod 0755 /usr/bin/dab-adapter && systemctl restart dab-adapter"
```

**Development on macOS with M-series SOC**:
Disable SSL for `paho` dependency by changing features from `vendored-ssl` to `bundled`.

```toml
paho-mqtt = { version = "0.12", default-features = false, features = ["bundled"] }
```

Also make sure `docker-desktop` is running.

## For Development/Testing - Option 2: Build on a PC and Running on a PC ##

Since this software uses Cargo package manager, the building process is straightforward:

```
$ cargo build
```

To execute dab-adapter in your PC, be sure you have mosquitto broker installed, and point to the target board IP.

```
$ cargo run -- -d <rdk-device-ip>
```

**Note:** The voice operators will not be available when running dab-adapter on PC. To use the voice operators, run `dab-adapter` on a RDK device.

**Note:** The `system/logs/*` operators read `/opt/logs` and the crash dump folders directly, so they are also only available when `dab-adapter` runs on the RDK device.

## For Production ##

Install [cargo bitbake](https://github.com/meta-rust/cargo-bitbake) and create a bitbake recipe and integrate it on Yocto build of RDK.

```
$ cargo install --locked cargo-bitbake
$ cargo bitbake
```


## Usage ##

```
dab-adapter --help

USAGE:
    dab-adapter [OPTIONS]

OPTIONS:
    -b, --broker <MQTT_HOST>    The MQTT broker host name or IP (default: localhost)
    -d, --device <DEVICE>       The device host name or IP (default: localhost)
    -h, --help                  Print help information
    -p, --port <MQTT_PORT>      The MQTT broker port (default: 1883)
    -v, --version               Print the version information
```

### Settings ###

To configure dab-adapter a configuration file `/etc/dab/settings.json` can be used, with the following structure:

```json
{
    "supported_languages": ["en-US", "es-US"],
    "audio_volume_range": {
     "max": 110,
     "min": 50
    }
}
```

#### Available settings ####

1. `supported_languages`
It must be in a form of an array of RFC 5646 language tags. If this field is not provided, or if the deserialization of settings fails, `supported_languagess` falls back to `en-US`.

2. `audio_volume_range`
It is a object with `min` and `max` fields. This is used to indicate possible audio volume range. If this field is not provided, or if the deserialization of settings fails, `audio_volume_range` falls back to `{min: 0, max: 100}`.

## Device ID ##

In this implementation for RDK, the Device ID as specified by DAB is given by the `org.rdk.System.getDeviceInfo`` method of [RDK plugin](https://rdkcentral.github.io/rdkservices/#/api/SystemPlugin).

## Implementations ##

This adapter supports the three full protocol implementation types:

### Option 1: "On Device" Implementation ###

![Option 1: "On Device" Implementation](doc/Option1.png)

```
$ dab-adapter
```

### Option 2: Remote Broker Implementation ###

![Option 2: Remote Broker Implementation](doc/Option2.png)

Let's suppose `192.168.0.100` as the MQTT Broker IP address:

```
$ dab-adapter -b 192.168.0.100
```

### Option 3: "Bridge" Implementation ###

![Option 3: "Bridge" Implementation](doc/Option3.png)

Let's suppose `192.168.0.200` as the RDK Device (Device Under Test) IP address:

```
$ dab-adapter -d 192.168.0.200
```

## DAB Operations Currently Supported ##

This version currently supports the following DAB operations:

### Applications ###

| Request Topic                    | Supported |
|----------------------------------|-----------|
| applications/list                |    Yes    |
| applications/launch              |    Yes    |
| applications/launch-with-content |    Yes    |
| applications/get-state           |    Yes    |
| applications/exit                |    Yes    |
| device/info                      |    Yes    |
| system/restart                   |    Yes    |
| system/logs/start-collection     |    Yes    |
| system/logs/stop-collection      |    Yes    |
| system/power-mode/get            |    Yes    |
| system/power-mode/set            |    Yes    |
| system/factory-reset             |    Yes    |
| system/settings/list             |    Yes    |
| system/settings/get              |    Yes    |
| system/settings/set              |    Yes    |
| input/key/list                   |    Yes    |
| input/key-press                  |    Yes    |
| input/long-key-press             |    Yes    |
| output/image                     |    Yes    |
| device-telemetry/start           |     -     |
| device-telemetry/stop            |     -     |
| app-telemetry/start              |     -     |
| app-telemetry/stop               |     -     |
| health-check/get                 |    Yes    |
| voice/list                       |    Yes    |
| voice/send-audio                 |    Yes    |
| voice/send-text                  |    Yes    |
