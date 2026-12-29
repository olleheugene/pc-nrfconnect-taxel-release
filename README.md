# Test Assist Framework for nRF Connect for Desktop

> Test Assist Framework is a personal project. It is not an official tool of
> Nordic Semiconductor, and Nordic Semiconductor does not provide support or
> warranty for it. nRF is a trademark of Nordic Semiconductor ASA.

Test Assist Framework is an app for nRF Connect for Desktop that runs the test
steps of a Nordic IC board (the DUT) one after another and reports PASS or FAIL
for each of them. It is meant for bench checks and small production runs: you
put the steps you need in a sequence, press **Run All Cards**, and get a result
table and a report.

This repository holds the **releases** of the app (the installable packages and
the source list for the nRF Connect for Desktop launcher). The source code is
not published here.

## What it does

-   **Test steps are cards.** A card is one test: read the chip, measure the
    current, check a crystal, run a radio test, program or read the UICR, and so
    on. Cards are picked from a list on the DASHBOARD and arranged into a
    sequence. Each card has its own settings and its own pass/fail criteria.
-   **Built-in cards** cover chip information, current measurements with a
    Power Profiler Kit II (idle, MCU load, radio TX/RX, DTM TX/RX), DTM and BLE
    link tests, the 32 MHz and 32 kHz clocks, RAM and flash pattern tests,
    firmware flashing and reading, UICR read and write, and device recovery.
-   **Recipes.** A sequence with all its settings is saved as a recipe in one of
    the RECIPE slots of the side panel and loaded again later. Recipes can be
    exported and imported as files.
-   **Results and reports.** The SUMMARY tab shows one row per execution (brief)
    or the full result of every card (detail: metrics, charts, logs). The
    results can be saved as a PDF, HTML or text report. Rows that are the
    problem are marked in yellow.
-   **Test Environment.** A diagram of the setup (DUT, PPK2, helper boards) that
    follows the sequence you edit and can be shown in a window of its own.
-   **Mock mode.** Runs the sequence without hardware, to try a recipe or a
    custom card.
-   **Your own cards.** A card is one plain JavaScript file. Drop it on the
    DASHBOARD (or use **Add card file...**) and it is available at once, no
    rebuild and no restart. The package includes a template and the notes an AI
    agent needs to write a card for you.

## Install

Requires nRF Connect for Desktop 5.2.0 or newer. Add the source of this
repository and install the app from the app list. The launcher then updates it:
an **Update** button appears when there is a new version, and **Install other
version** and **Uninstall** are in the menu next to **Open**.

1. Open **Settings** > **App sources** > **Add source**.
2. Enter this URL and click **Add**:

   ```
   https://raw.githubusercontent.com/olleheugene/pc-nrfconnect-taxel-release/main/registry/source.json
   ```

3. Click **Install** at Test Assist Framework in the app list, then **Open**.

The source is listed as **eugene-taxel** under **App sources**. If the launcher
answers "there already is a source with the name ...", a source with that name
is already added: remove it first, or check that you did not add this one
before.

Your own cards are kept in the app's data folder (on macOS
`~/Library/Application Support/nrfconnect/pc-nrfconnect-taxel/extra-cards`) and
are not touched by an update.

To install a package by hand, download the `.tgz` of a release and drag it into
nRF Connect for Desktop.

## What you need

-   nRF Connect for Desktop 5.2.0 or newer (its built-in nrfutil is used).
-   A Nordic board with a debugger connection (SWD) for most cards. The current
    cards need a Power Profiler Kit II; the BLE Link Test uses an nRF52840
    Dongle as the tester.
-   Test Assist Framework must only be used with Nordic Semiconductor
    integrated circuits (see the license).

## Releases

Every version has a release here with the package
`pc-nrfconnect-taxel-<version>.tgz` and its notes. The change history is in
[Changelog.md](Changelog.md).

## Support

This is a personal project. Questions and problems: open an
[issue](https://github.com/olleheugene/pc-nrfconnect-taxel-release/issues) in
this repository. Please do not contact Nordic Semiconductor about this app.

## License

The packages are distributed in binary form under the Nordic 4-Clause license
(`LicenseRef-Nordic-4-Clause`, see [LICENSE](LICENSE)). The terms that matter:
the software, with or without modification, must only be used with a Nordic
Semiconductor integrated circuit; binary redistributions must reproduce the
copyright notice and the disclaimer; the binary must not be reverse engineered,
decompiled, modified or disassembled. Parts of the app are adapted from Nordic's
Power Profiler app (Copyright (c) 2015 Nordic Semiconductor ASA).
