# microWakeWord Trainer (Home Assistant integration)

Experimental integration for the [TaterTotterson microWakeWord Trainer](https://github.com/TaterTotterson/microWakeWord-Trainer-Nvidia-Docker). Install through Home Assistant Marketplace / HACS using the repository URL `https://github.com/websterwh/microWakeWords`, or place the `custom_components/mww_trainer` folder in Home Assistant's config directory and restart Home Assistant.

## Setup

In **Settings → Devices & services → Add integration → microWakeWord Trainer**, choose:

1. **Trainer URL** (the address Home Assistant can reach).
2. **Wake word / model name** (trainer catalog key or display name, such as Alexa).
3. **Wake-word devices** (select one or multiple ESPHome trainer devices, EchoLocal or techo5 satellites).
4. Optional additional training target phrases and automatic update mode.

You do **not** need to select individual entity IDs. For direct ESPHome devices the integration discovers the update button, the model manifest text field and the active-target text field from the chosen device. The update status, update counter and loaded-model digest are read from the device on demand (see [Deployment state read on demand](#deployment-state-read-on-demand)); firmware that still publishes them as entities keeps working. Compatible devices are detected by available features, not by Voice PE model name.

## Deployment state read on demand

The pull status, the update counter, the allowlist the firmware actually applied, and the digest of the loaded model used to be four diagnostic entities on the satellite's device page. Only this integration ever read them, so they were deleted. Hiding them could not work: Home Assistant lists every enabled entity on a device page and merely marks it "(Hidden)".

Current firmware exposes an ESPHome action, `mww_status`, which returns those four values as JSON. Home Assistant publishes it as `esphome.<node>_mww_status`, and the integration calls it on every trainer refresh, every 15 seconds (to catch a model deployed by hand), and once a second while it installs one.

Nothing has to be enabled on the ESPHome device. The "Allow the device to perform Home Assistant actions" option guards only the opposite direction — a device calling into Home Assistant — so having Home Assistant call the device needs no permission. Building the action requires **ESPHome 2025.12 or newer**, where action responses were added.

Once a satellite answers, the integration also removes the entity-registry entries the previous firmware created, so those rows disappear on their own. Expect **one ESPHome reflash** to get the action; the Home Assistant integration update alone cannot remove the entities.

## Supported backends

| Backend | Publish/update | Confirmation | Captured audio |
| --- | --- | --- | --- |
| ESPHome with this repository's `mww_trainer.yaml` package | Install model into device's A/B runtime slots, no firmware reflash | Device's success status **and** increased update counter | Wake detections and close misses for explicitly configured training targets only |
| [EchoLocal](https://github.com/ygelfand/echolocal) | Publish model into Home Assistant's `custom_wake_words` directory | **Publication only**; not device installation | Not yet integrated with the TaterTotterson trainer |
| [techo5](https://github.com/HuskerMinion/techo5) | Publish model into Home Assistant's `custom_wake_words` directory | **Publication only**; not device installation | Not yet integrated with the TaterTotterson trainer |

**For EchoLocal and techo5:** After publication, **restart Home Assistant** to load the custom wake-word catalog, and select the wake word in the Assist satellite's settings. Both systems support fetching Home Assistant-offered custom wake-word models. Publishing a model is **not** a claim that the satellite has installed or activated it. No firmware reflash is necessary on these devices for this catalog route. techo5 also has a direct upload option in its own authenticated setup page, but the integration deliberately does not bypass that security flow.

**Note:** techo5 documents a difference in wake-score behavior for models uploaded through its setup page versus Home Assistant. If a catalog-installed model is insensitive, follow techo5's own upload instructions.

## Updates and capture safety

The integration compares trained model SHA-256 checksums every five minutes. In manual mode, install from the **Wake word model** update entity. In automatic mode the switch automatically installs to a direct ESPHome device, or **publishes** a new model to the HA custom-wake-word catalog for EchoLocal/techo5. Publishing does not restart HA or silently change the satellite's selected model.

For ESPHome capture, the trainer's `/api/auto_train` primary wake phrase plus explicitly listed optional additional phrases forms the allowlist. This prevents unrelated compiled wake words, including auxiliary words such as Stop, from being uploaded simply because they are loaded. Normal detection, timers, and voice pipelines are unchanged. This is not automatic discovery of both Home Assistant-selected assistant wake-word slots: any second training-target phrase must currently be entered explicitly.

Keep the old hash automation disabled while testing, and turn on automatic updates only after a successful manual test.

## Version 0.3.0 migration and trainer errors

After installing the Marketplace update, restart Home Assistant to reload the configuration-flow labels from `strings.json`. The setup and options flow now lets you select **multiple devices**. For an existing entry, use **Configure** to revise its selected devices. Each device has a separate native update entity; the automatic-updates switch applies to all devices in the trainer/model entry.

A trainer-side HTTP 500 on `/api/trained_wake_words/<model>.esphome.json` no longer prevents initial integration setup. The integration continues syncing training targets and tries the canonical `.wake-bundle.json` for catalog metadata. **Direct ESPHome model updates still require a working manifest endpoint**; the update entity reports its error and does not mark an installation successful. Check the trainer container's server traceback and repair/restart the trainer when that endpoint returns 500. Firmware does not need reflashing for these Home Assistant integration changes.

## Version 0.4.0: verified model versions and managed URLs

For direct ESPHome satellites, **Trainer Model Manifest URL**, **Trainer App URL** and **Trainer Active Wake Words** are synchronized by the Home Assistant integration. Do not edit those fields manually. An unavailable trainer manifest endpoint does **not** prevent its URL from being populated; direct installation still requires the trainer to serve a valid manifest.

The updated ESPHome package reports the **SHA-256 of the runtime model**, a hash of the actual validated .tflite bytes active in the runtime slot, including models restored from flash after reboot. HA compares that digest to the trainer's model checksum. (Firmware after 0.5.0 reports it over the native API instead of as an entity.) When a device has no readable fingerprint (older firmware, offline, or compiled-only fallback), its installed version is *unknown*, and no unverified update notification is shown. Automatic direct deployments wait for an installed hash. Model changes update HA immediately, without depending on integration deployment history.

**One ESPHome reflash is necessary to add the hash sensor and correct the runtime update button.** Afterwards install v0.4.0 through the Home Assistant Marketplace, restart Home Assistant, and verify that the runtime hash sensor is visible and the trainer URL entities are populated. The old update automation should remain disabled.

## Version 0.4.1: ESPHome text initialization

ESPHome template text entities may start in Home Assistant as `unknown`. The integration now sends the initial values via `text.set_value` even while a text field is `unknown`, instead of treating that state as a disconnected device. An actual `unavailable` device still waits for reconnection. The manifest URL is synchronized whether or not an HTTP request to that URL succeeds.

## Version 0.4.5: revision tracking instead of version numbers

A SHA-256 digest is a model's identity, not an ordered version. The update entity now reports **full 64-character digests** as installed/latest version and decides availability from a per-trainer/model revision ledger in Home Assistant's storage, never by comparing digests with each other (their hex ordering has nothing to do with age).

The ledger records the first revision ever seen as a **baseline**. Only a revision published after that baseline is advertised, and only when the satellite reports a *different* verified digest. Consequences:

- Initial setup never produces a false notification, and never deploys automatically, even if the satellite currently runs a compiled fallback or another wake word.
- A satellite whose runtime digest is unknown (offline, older firmware, compiled-only fallback) reports **unknown**, not "up to date" and not "update available".
- Re-observing the same digest (restart, re-publish of identical bytes, trainer rollback to the baseline) is not a new release.
- Automatic updates require a verified installed digest and a post-baseline revision, and stop after three attempts per revision so a failing install cannot loop.
- After a deployment the device's own runtime SHA-256 must equal the deployed model exactly, otherwise the installation is reported as unverified and not recorded. Firmware without the runtime-hash sensor still installs on explicit request, but keeps reporting an unknown installed version and stays out of automatic updates.

The 12-character abbreviations are now display-only (`installed_version_short`, `latest_version_short`, `release_summary`). This release also fixes a model download that could hash a truncated prefix of the `.tflite`, which produced phantom revisions: the body is read to EOF and checked against `Content-Length`.

Training capture targets come from the trainer's **active wake-word library selection** (`/api/wake_word_library` with `active: true`) plus explicitly configured additional phrases, rather than requiring auto-training to be enabled. An empty target list continues to disable capture. These changes require updating the **Home Assistant integration only**, not another ESPHome flash. The Voice PE's native entity list remains visible on its device page; the integration operates those entities automatically rather than changing their presentation.

## Version 0.5.0: the diagnostic entities are gone

The four trainer diagnostics are no longer entities at all, so nothing of theirs can appear on the satellite's device page. The firmware answers the `mww_status` action instead, and the integration reads that answer first, falling back to the old entities only for firmware that still publishes them. Requires the updated `mww_trainer.yaml` package built by ESPHome 2025.12 or newer; no ESPHome option needs enabling.

## Version 0.4.7: the trainer's version number on the device page

The satellite's device page showed the full 64-character **Runtime Model SHA256** value, which overflowed the row and told the user nothing. That firmware hid the sensor in Home Assistant's entity registry; version 0.5.0 deleted it (and its three siblings) instead of hiding them. The readable form is the **Trainer Model Version** field: the trainer's own publish number for the model the satellite is running (for example `v7`). If the satellite runs a model the trainer no longer lists, the field falls back to the 12-character digest prefix, and a compiled-only fallback shows `compiled`. The integration writes this field, so do not edit it manually.

The trainer reports publishes as numbered versions (`/api/wake_word_library/<key>/history`) but a satellite can only report a digest, so the number is recovered by matching the digest against the run artifacts and cached per digest. The update entity's installed/latest versions now use the same numbers when they are known.

**One ESPHome reflash is necessary** to add the `Trainer Model Version` text entity; Home Assistant integration updates alone cannot add it. Hiding the digest is only presentation: installed-model verification still compares the full digest.

## Version 0.4.6: shorter versions on the device page

Home Assistant prints the update entity's installed and latest version on the device page, so a full 64-character digest fills that row. Both strings are now the 12-character display form (for example `342c5ec7ce38`). Installed and latest still shorten identically, so equality between them is unchanged, and `has_update` still comes from the revision ledger. Full digests remain available in the entity attributes (`trainer_model_hash`, `installed_hash`, `baseline_hash`) and decide every revision comparison; nothing is truncated internally.
