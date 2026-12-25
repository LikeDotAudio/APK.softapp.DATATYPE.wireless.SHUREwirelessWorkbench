# Operator manual: DATATYPE.wireless.SHUREwirelessWorkbench

## Purpose

The worker reads a Shure Wireless Workbench show file. It accepts plain XML and a zipped show. It returns one record for each channel that carries a usable frequency.

The worker has no screen of its own. It takes jobs from the message bus and answers on the message bus. The panel that shows the table is in the Data Migration tab of APK.audio.

![Output of read-only commands in this repository](../📸Shots/DATATYPE.wireless.SHUREwirelessWorkbench-output.png)

Figure 1. Real output of read-only commands run in this repository: the configuration, the files and the Python edge tests.

## Before you start

- You need a Shure Wireless Workbench show file.
- The file must be 16 MiB or smaller.
- The broker and the worker containers must run.
- Save the show from Wireless Workbench. Do not edit the XML.

## Start the worker

1. Set the variable `APK_DEPS_TOKEN` for the image build.
2. Run `docker compose -f PODS/POD.workers/Docker/docker-compose.yml up -d --build wireless-wwb` from the APK.audio root.
3. Check that the container `Worker-WIRELESS_WWB` is healthy.

The worker opens no network port. Its only door is the bus.

## Import a file in the panel

1. Open the Data Migration tab.
2. Open the frame for this format.
3. Press the button **LOOK FOR WORKBENCH FILE (.wwb, .shw)...**.
4. Select the file.
5. Wait for the table to fill.

The browser reads the file and sends its content as a job. The panel sends no file path. The table shows these columns: channel_name, device_name, manufacturer, model, band, channel_number, frequency_mhz, zone.

## What the worker reads in the show

1. The parser unpacks a file that starts with the zip signature. It reads each member as XML.
2. A `device` element gives the id, manufacturer, model, device name, band and zone.
3. A `channel` element gives the number, channel name and frequency in kHz.

## Import a file from the bus

1. Subscribe to `APK.audio/System/Protocols/wireless_wwb/incoming/result`.
2. Build a job with a `job_id`, a `filename` and either `text` or `content_b64`.
3. Publish the job to `APK.audio/System/Protocols/wireless_wwb/outgoing/job`. Do not set the retain flag.
4. Wait for the answer with the same `job_id`.
5. Read `ok` first. When `ok` is false, read `error`.

The answer is not retained. A client that subscribes late does not get it.

## See the imported carriers

The worker keeps the carriers of each imported file until you import a file with the same name again. It also keeps them until it restarts. Each carrier appears on the bus under `APK.audio/System/Protocols/wireless_wwb/Device/`. A carrier has the status `discovered`. That means that a plan names it. It does not mean that a transmitter answered.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| No answer arrives. | The worker container is not running, or the broker is down. | Start the broker and the worker. |
| The answer says the job has no job_id. | The job has no `job_id` string. | Add a `job_id`. |
| The answer says the job carries neither text nor content_b64. | The file content is missing. | Add the content. |
| The answer says the file is too large. | The file is larger than 16 MiB. | Split the file. |
| `status` is `empty`. | No row has a usable frequency. | Check the file and `skipped_rows`. |
| A second job gets a busy answer. | One job runs at a time. | Send it again later. |
| The answer is an error for a zipped show. | The zip file is damaged. | Save the show again from Workbench. |
| The manufacturer or model is empty. | The show does not say it. | No action. The worker does not guess. |

## Limits

- Usable frequencies are above 100 MHz and below 3000 MHz.
- A plain XML file with no channel gives an empty result, not an error.
- A device MAC address is not used as identity.
