# Contracts: DATATYPE.wireless.SHUREwirelessWorkbench

Each line gives the code that keeps the contract. Paths are relative to this repository.

## MQTT topics

| Topic | Direction | Retained | Payload | Kept by |
|---|---|---|---|---|
| `APK.audio/System/Protocols/wireless_wwb/outgoing/job` | subscribe | no | `{job_id, filename?, text? \| content_b64?}` | `SRC/src/lib.rs:6` |
| `APK.audio/System/Protocols/wireless_wwb/incoming/result` | publish | no | `{schema:1, job_id, tool, ok, result, error, elapsed_ms}` | `SRC/src/lib.rs:7` |
| `APK.audio/System/Protocols/wireless_wwb/incoming/api` | publish | yes | the worker's self description, written by `apk-plugin-runner` | `SRC/src/lib.rs:105` |
| `APK.audio/System/Protocols/wireless_wwb/Device/{key}/{leaf}` | publish | no | one topic per leaf, restated every `restate_s` | `SRC/src/carriers.rs:7` |
| `APK.audio/Discovery/wireless_wwb/{deviceId}` | publish | per runner | DiscoveryPresence, status `discovered` | `SRC/src/carriers.rs:8` |

The `text` field wins over `content_b64`. A job over `max_job_bytes`, or without a `job_id`, is answered with `ok: false`. The job reader is `read_file_job` in the wireless kernel (DATATYPE.wireless.CSV, `SRC/kernel/src/job.rs`). `tool` is `DATATYPE.wireless.SHUREwirelessWorkbench` (`SRC/src/lib.rs:34`).

## Result document

`result` is `{status, source_format: "Shure_WWB_SHW", file_path, total_channels, skipped_rows, channels[]}`. Each entry is `{device_uid, device_name, manufacturer, model, band, channel_number, channel_name, frequency_mhz, zone}`. The shape is pinned by the test `the_result_shape_is_pinned` (`SRC/src/lib.rs:231`).

## Carrier leaves and identity

Leaves: `name`, `device_class` (`Wireless Transmitter`), `frequency_mhz`, `channel`, `band`, `model`, `manufacturer`, `device`, `zone`, `group`, `source_file` (`SRC/src/carriers.rs:51`). A value the file does not carry is `-`. An empty `band` takes the ITU band of the frequency (`SRC/src/carriers.rs:141`).

`deviceId` is `wireless_wwb:plan:{fnv1a64(unit)}` (`SRC/src/carriers.rs:23`). The unit for this format is: the device id and the channel number. Without an id: file, device name, model, band, channel number, channel name (`SRC/src/lib.rs:62`). An address is never an identity.

## Configuration, `SRC/config.ini` section `[wireless_wwb]`

| Key | Value shipped | Read by |
|---|---|---|
| `raise`, `enabled` | `compose`, `true` | `apk-plugin-runner` |
| `max_job_bytes` | 16777216 | `SRC/src/lib.rs:43` |
| `restate_s` | 30 | `SRC/src/carriers.rs:224` |
| `presence_protocols`, `presence_inactive_after_s` | `wireless_wwb`, 90 | runner presence tracker |

The file is compiled into the binary (`SRC/src/lib.rs:37`).

## Environment variables

| Variable | Default | Meaning | Kept by |
|---|---|---|---|
| `MQTT_HOST`, `MQTT_PORT` | `broker`, `1883` (from `APK_WORKER_MQTT_HOST`/`PORT`) | broker address | `Docker/docker-compose.yml:46` |
| `APK_MQTT_USERNAME`, `APK_MQTT_PASSWORD` | empty | broker sign-in | `Docker/docker-compose.yml:48` |
| `APK_NODE`, `APK_IMAGE_REV`, `APK_POD` | empty, `unstamped`, `POD.workers` | reported in `incoming/api` | `Docker/docker-compose.yml:55` |
| `APK_TELEMETRY_PORT` | 8228 | telemetry port; 0 turns it off | `SRC/agent.toml:20` |

## HTTP and container

| Item | Value | Kept by |
|---|---|---|
| `GET /status`, `GET /telemetry` | 127.0.0.1:8228 inside the container; not published | `SRC/agent.toml:21` |
| Health check | `apk-plugin-health` | `Docker/docker-compose.yml:60` |
| Container | `Worker-WIRELESS_WWB`, project `workers`, read-only root, all capabilities dropped | `Docker/docker-compose.yml:28` |

## Input format

| Element | Read | Kept by |
|---|---|---|
| zip signature `PK\x03\x04` | unpack, read every member | `SRC/importer/src/lib.rs:42` |
| `<device>` children | `id`, `manufacturer`, `model`, `device_name`, `band`, `zone` | `SRC/importer/src/lib.rs:243` |
| `<channel number>` | `channel_name`, `frequency` in kHz, converted to MHz | `SRC/importer/src/lib.rs:260` |

## Library contracts

| Item | What it is | Where |
|---|---|---|
| `WwbChannel`, `WwbParseResult` | the parser types; absent values are `None` | `SRC/importer/src/lib.rs:13` |
| `apkaudio-wireless-kernel` | frequency rule, status word, job envelope; taken by git revision from DATATYPE.wireless.CSV | `SRC/Cargo.toml:9` |
| `IMPORT.file.SHOW/Entry.py` | `convert_shure_wwb_shw_to_markers(path)` over `oaRustCore.showfile_unpacker` | `IMPORT.file.SHOW/Entry.py:41` |

The `IMPORT.file.SHOW` tests find the `apk_wireless_import` package in the sibling DATATYPE.wireless.CSV folder, or in `APK_WIRELESS_IMPORT_DIR` (`IMPORT.file.SHOW/Tests/conftest.py:20`).

## Outside standards and shared contracts

- MQTT, through the shared runner `apk-plugin-runner` and `apkaudio-contracts`, tag `sdk-v2.5` (`SRC/Cargo.toml:36`).
- MHz frequencies; ITU band names VHF and UHF for the carrier `band` leaf.

## Self-test, build and dependency contracts

| Item | Contract | Kept by |
|---|---|---|
| `APK.audio/System/Protocols/wireless_wwb/outgoing/selftest_run` | the runner answers it with the report of `self_test(depth)`. Checks, all of depth `Own`: `landing_spots_build`, `config_section_still_names_this_module`, `a_job_round_trips_through_the_parser` (a small show; expects 2 channels and 1 skipped channel) | `SRC/src/self_test.rs` |
| Job packet limit | MQTT maximum packet = `max_job_bytes / 3 * 4 + 64 KiB` | `SRC/src/lib.rs`, `run_job_agent` |
| Health check timing | every 60 s (start 5 s, start period 20 s), timeout 5 s, 3 retries | `Docker/docker-compose.yml` |
| Networks | `default` = `workers`; `bus` = external `apk-audio_default` | `Docker/docker-compose.yml` |
| Image | `worker-wireless-wwb:local`; user `worker`, uid 10001 | `Docker/Dockerfile` |
| `APK_DEPS_TOKEN` | BuildKit secret `apk_deps_token`, used to fetch the pinned sibling repositories; never a build argument. Not used at run time | `Docker/docker-compose.yml:81`, `Docker/Dockerfile` |
| Pinned git sources | `apkaudio-wireless-kernel` at rev `235ab6df` of DATATYPE.wireless.CSV | `SRC/Cargo.toml`, `SRC/importer/Cargo.toml` |
| `IMPORT.file.SHOW/requirements.txt` | pins `apk-wireless-import` at a DATATYPE.wireless.CSV rev; `oaRustCore` is optional | `IMPORT.file.SHOW/requirements.txt` |

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/System/Protocols/wireless_test/Device/wireless_test_plan_` | `SRC/src/carriers.rs:257` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<token>/Device/{key}/{leaf}` |
| `APK.audio/System/Protocols/wireless_wwb/Device/wireless_wwb_plan_` | `SRC/src/lib.rs:260` | test value in unit test code: instance of pattern `APK.audio/System/Protocols/<token>/Device/{key}/{leaf}` |

## Audit coverage

Audit of 2026-12-24.

Read: `SRC/src/lib.rs` (code), `SRC/src/carriers.rs` (read once; the file is byte-identical in the five wireless repositories), `SRC/src/bin/apk-plugin-health.rs` (identical), `SRC/src/bin/apk-worker-*.rs`, `SRC/agent.toml`, `SRC/config.ini`, `SRC/check.sh`, `display.json`, `Docker/docker-compose.yml`, `Docker/Dockerfile`, `SRC/Cargo.toml`, `SRC/importer/src/lib.rs`, `SRC/src/self_test.rs`, `SRC/importer/Cargo.toml`, `SRC/importer/tests/fixtures.rs`, `IMPORT.file.SHOW/Entry.py` (from line 20), the head and element names of `test_data/venue.shw`.

Not read line by line: the second part of the unit-test module of `SRC/src/lib.rs`, the header of `Entry.py`, `Tests/test_entry.py` (same size as the IAS file, not compared), `Tests/conftest.py` and `requirements.txt` (byte-identical to IAS, read there), `README.md`, `.gitignore`. Not read: `SRC/Cargo.lock`, the rest of `venue.shw` (bulk data).
