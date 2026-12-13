# UNO Q Event Batch Provisioner

Use [Fresh batch of boards](#fresh-batch-of-boards) for first-time setup or [Boards already in rotation](#boards-already-in-rotation) to update Arduino Linux without renaming boards.

Both workflows use a Mac with Python 3, Git, ADB, and USB data cables or a powered hub. Each board must boot Arduino Linux, appear in `adb devices`, and have internet access during the update.

From the cloned repository, install ADB if needed and create `.env` if it doesn't already exist.

```sh
brew install android-platform-tools
test -f .env || install -m 600 .env.example .env
```

Keep `.env` private. Both workflows source it as Bash and overwrite `/home/arduino/.env` on each target with the Mac's copy (mode `0600`).

## Fresh batch of boards

Use this workflow to assign names, configure Wi-Fi and a shared password, and update the software. Allow at least 5 GB free on the Mac for the cache, which the script downloads once and reuses across batches.

1. Set `UNOQ_WIFI_SSID`, `UNOQ_WIFI_PASSWORD`, and `UNOQ_DEFAULT_PASSWORD` in `.env`.
2. Disconnect unrelated ADB devices. Run the batch command with the number of boards. This example provisions five boards.

   ```sh
   ./uno-q.sh 5
   ```

3. At the naming prompt, enter a pattern such as `SCL.UNOQxxx`. Plug in one board at a time, label it when its serial and name appear, and leave it connected. This example assigns `SCL.UNOQ001` through `SCL.UNOQ005`. Provisioning starts automatically when the count is reached.
4. Follow the [post-update checks](#after-either-workflow). Test the workshop app on the first board before starting the next batch.

| Task | Command |
| --- | --- |
| Download the cache before the event | `python3 unoq-cache.py --prepare` |
| Number the next five boards 006–010 | Disconnect the previous batch, then run `UNOQ_NAME_START=6 ./uno-q.sh 5` with the same pattern |
| Retry full provisioning | Reconnect the enrolled batch and run `./uno-q-update.sh` |

## Boards already in rotation

Use `./uno-q-bulk-update.sh` for software updates only. It skips enrollment and preserves each board's hostname, Wi-Fi, DNS, password, and App Lab settings.

Make sure the boards are already online and `UNOQ_DEFAULT_PASSWORD` in `.env` matches their current shared password. If any target fails the password check, the whole batch stops before updates start.

**For the full enrolled batch**, connect every board listed in `.unoq-devices.tsv`. The updater skips devices outside that registry.

```sh
./uno-q-bulk-update.sh
```

**For a subset or boards named elsewhere**, disconnect unrelated devices and check `adb devices` first. This command ignores the registry and targets **every connected ADB device**.

```sh
./uno-q-bulk-update.sh --all-connected
```

## After either workflow

Read the per-board results. After a successful update, reboot each board and check its hostname, Wi-Fi, running kernel, and the `arduino-app-cli` and `arduino-router` services. Allow a minute for Wi-Fi to reconnect.

A USB timeout can leave an update running on the board. Wait for package and image operations to finish before retrying or rebooting.

## Publish the cache

Before sharing the clone URL, publish the baseline cache to the repository’s GitHub Releases. From the maintainer checkout with the complete cache, run:

```sh
python3 unoq-cache.py --verify
(cd package-cache && tar -cf ../packages.tar *.deb)
gh release create unoq-cache-v1 image-cache/*.tar packages.tar --title "UNO Q provisioning cache v1" --notes "ARM64 packages and images"
```
