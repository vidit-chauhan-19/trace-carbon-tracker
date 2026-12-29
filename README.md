# Trace — personal digital activity record

Trace records daily Instagram, YouTube, Facebook, Snapchat and Reddit hours, AI prompts, and Google searches. It saves dated entries in a SQLite database on your computer and estimates operational emissions.

## Run on this computer

Requires Python 3.9 or newer. No packages need to be installed.

1. Open a terminal in this folder.
2. Run `python app.py`.
3. Open <http://127.0.0.1:8765>.

The SQLite database is created beside the app and stays on this computer. Saving a date again updates that entry.

## Open it on an Android phone

For a phone on the same trusted Wi-Fi, run `python app.py --host 0.0.0.0` on the computer. Find the computer’s local IPv4 address and enter `http://<computer-ip>:8765` in the APK. The phone and computer must stay on the same network. This does not publish the app to the internet. Use the default `python app.py` command for computer-only localhost access.

## Estimate method

- Social/video hours: 55 g CO2e per hour, a broad streaming proxy.
- AI prompts: 0.24 Wh per text prompt multiplied by the saved grid intensity.
- Google searches: 0.30 Wh per query multiplied by the saved grid intensity.

These are directional estimates, not phone-specific power measurements. Emissions vary by app, model, device, network, region, and electricity supply.
