## 1.4.6

-   Every card in the sequence has a **▶** button that runs only that card (also a card that is turned off), once, whatever "Repeat sequence" says. The other results stay. Setup cards before it (the PPK2 config) are not run but give their settings to the card, and the Target Board's settings apply as in a full run. **Stop** in the side panel stops it.

## 1.4.5

-   The packages and the source list for the launcher are published in the public repository pc-nrfconnect-taxel-release (add the source `https://raw.githubusercontent.com/olleheugene/pc-nrfconnect-taxel-release/main/registry/source.json`); this source repository stays private. The ABOUT tab links to it.
-   The app says that it is a personal project and not an official tool of Nordic Semiconductor: at the bottom of the side panel, at the top of the README pane, in the README and in the app description of the launcher, and in the Documentation card of the ABOUT tab with a link to the GitHub repository.

## 1.4.4

-   Install from the launcher: add the source `https://raw.githubusercontent.com/olleheugene/pc-nrfconnect-taxel-release/main/registry/source.json` (Settings > App sources > Add source) and install Test Assist Framework from the app list. The launcher then updates it, and **Uninstall** is in the menu next to **Open**.
-   The update from GitHub inside the app (added in 1.4.3) is removed; the launcher does the updating. `npm run release` makes the tag, the GitHub release and the registry.
-   Custom cards folder: an app installed from the launcher's source uses `extra-cards` in the app's data folder (kept across updates); a local install keeps using `~/.nrfconnect-apps/local/pc-nrfconnect-taxel/extra-cards` while it exists. `TAXEL_CARDS_DIR` still overrides.

## 1.4.3

-   Updates from GitHub: at start-up the app looks for a newer release. A dialog
    shows its release notes and asks whether to update; download and
    installation share one progress bar. A version can be skipped. Your own
    cards in `extra-cards` are kept. Restart nRF Connect for Desktop after an
    update. The module (`src/updater`) is taken from ATCMDer.

## 1.4.2

-   The result table shows in yellow the rows a card marks as the problem (also
    in the HTML/PDF report; `!` in the text report). GPIO Port Check marks the
    pins that are wrong. Custom cards: `highlight` on the result.
-   GPIO Port Check (example card), SWD read: the selected pins are made inputs
    with the input buffer connected first (**Connect the input buffers first**,
    on by default, with **Pull on the inputs**), then the chip is reset. After
    reset the buffers are disconnected and IN read Low whatever a pin was tied
    to, so a pin on VDD passed as Low.
-   MCU Full Load Test: the run time is 1 min by default (was 10 min).
-   The Flash Test's agreement **I understand: the tested flash is erased and
    wears out** is on the **Target Board** now: a **Flash wear** question of its
    Quick Guide, asked while a Flash Test is in the sequence (a Flash Test added
    after the board was set up asks to set it up again). Recipes from before
    move it to the board (allowed when every Flash Test had it on). Custom cards
    can ask for it too (`boardConfirms`).
-   32kHz Crystal(LFXO) Test with **nRF54L: search the best internal load
    capacitance** on: the test PASSes unless it cannot run (the crystal does not
    start, nothing is measured); the ppm, drift and start-up limits are shown,
    not applied. The offset scale shows the best setting's offset
    (`best 17 pF: -3 ppm`), the board's in grey.

## 1.4.1

-   **32kHz Crystal(LFXO) Test**: a large offset (more than half the ppm limit,
    or a FAIL) gives a **Load capacitor advice** among the results: the range of
    load capacitance that should bring it near 0 ppm, as settings of the chip
    (nRF54L internal pF, nRF5340 6 / 7 / 9 pF, or more / less on each external
    capacitor), from a crystal that pulls much to one that pulls little, and
    which to try first. Measure again after the change.
    -   **nRF54L: search the best internal load capacitance** (off by default):
        after the test, the internal setting nearest 0 ppm is searched (0.5 pF
        steps, one per INTCAP of the chip's trim, each guess from the slope
        measured so far, usually 2 to 6 settings, 4 s windows); the results show
        every setting measured, the best one (of the two settings around 0 ppm,
        with its INTCAP) and where it crosses 0 ppm, also as a graph (offset
        against load capacitance, the settings numbered in the order measured).
        It replaces the estimate and does not change PASS/FAIL.
    -   The advice and the search say they are for reference only: confirm the
        value with precision measurement equipment before using it.
-   32kHz Crystal(LFXO) Test: the samples, interval and drift settings show
    again (they depend on the Target Board's 32 MHz crystal, and were hidden
    since the crystals moved to it).
-   A card added after the Target Board was set up that needs more of it (a
    port, the crystals, the debugger) marks the board **Set it up again**, with
    **Set up now** (the Quick Guide at the first new question, tagged NEW) or
    **Keep as is**.
-   **Target Board** serial ports: the DUT's DTM UART (Test Target Port, with
    its baudrate), the companion's and the HCI dongle's; a card whose own port
    is empty uses the board's (its own field is behind **More settings** and
    shows the board's). The Quick Guide asks for them only when a card of the
    sequence has that port, and for the chip and crystals only with a clock
    test. With a Target Board the ports have no **Apply all**; the board
    debugger's DTM port (a DK VCOM) becomes the board's Test Target Port while
    that is empty. Recipes from before move the port most cards used to the
    board.
-   The ±limit scale: its tick labels get smaller on a wide scale, and the
    half-limit ones give way when they would overlap.

## 1.4.0

-   **Estimated time** before a run: under **Run All Cards** (the whole sequence
    with its repeats, or per pass when it repeats until stopped) and on each
    step (`≈ 35 s`). A step counts with the time it took the last time it passed
    with the same settings (kept between launches; mock runs and FAILs are not
    kept), or else with its card's estimate from its settings (`(est.)`). During
    a run it shows the time left. Custom cards can give one (`estimateSec`).
-   Next to the recipe name: the estimated time, the time left and the time
    elapsed during a run; after it, what the run took.
-   During a run the step list scrolls to the step that runs.
-   **Target Board** card (Setup): the board under test, set once for the
    sequence, always on top of it (added when a card takes a debugger).
    -   Its Debugger Serial Number is used by every card whose own is empty; the
        cards' own field is behind **More settings** and shows the board's. With
        a Target Board a debugger has no **Apply all**; the DTM cards without a
        Test Target Port get the board debugger's DTM port.
    -   Its **Chip** is **Auto** by default: the clock tests (32 kHz, 32 MHz,
        LFRC) test the chip the debugger finds; a chip set here makes them FAIL
        on another one.
    -   The crystals (fitted or not, load capacitors) are set here, not on each
        clock test: the LFXO, HFXO and LFRC cards no longer have a Device or
        crystal settings, and **Apply all** of the crystal settings is gone.
    -   **Quick Guide / Summary / Form** switch, the Quick Guide by default: it
        asks one question at a time, with the list of the questions on the left
        (as in the Quick Start app; a click goes to one): the debugger (picked
        when it is the only one connected), the chip (**Detect chip** reads it
        over SWD, read only), the 32 kHz crystal, the 32 MHz crystal, the
        firmware. **Finish** shows the Summary, the answers per question; Form
        shows all settings. Custom cards can have one too (`guide`).
    -   **Tests may replace the firmware on the chip** (off by default, a guided
        question of its own): the one agreement for every card that programs a
        test firmware (32 kHz, 32 MHz, LFRC, MCU Full Load, PPK Idle / Full Load
        / Radio TX / Radio RX); their own "I understand: the firmware on the
        chip is replaced" is gone. A recipe from before allows it only when
        every such card had it on.
    -   **Tests may erase the whole chip (all flash and the UICR)** (off by
        default, the same question): Recover Device and the RAM Test's recover
        need it; their own "I understand: the whole chip is erased" / "...all
        flash and the UICR are erased" are gone, and a recipe from before moves
        them to the board (allowed when every such card had it on). Flash wear
        (Flash Test) and the UICR lock still ask on their cards.
    -   Recipes and slots from before get a Target Board when loaded: the
        debugger most cards used (a card with another keeps it), the chip and
        crystals of the first clock card.
-   The nPM1012 cards (**PMIC SHPHLD Pass-through**, **PMIC Ship Mode**) are no
    longer built in: they are the example custom card file
    `extra-cards/npm1012_pmic.js`, with the same ids (saved recipes keep working
    while the file is in the extra-cards folder). The helper board's series is
    now a setting (**Jig board**). They are listed under Custom; the PMIC group
    is gone. Custom cards also get `taxel.sleep` and `taxel.sleepCancellable`.
-   **MCU Full Load Test** card (Memory): a soak run with no PPK2. A test
    firmware keeps the CPU at its highest clock on the HFXO, writing and
    checking a pattern over the RAM and computing, for the time set (default 10
    min, up to 24 h); over SWD the card checks every few seconds that its pass
    counter keeps rising (no hang, no reset) and no RAM word was wrong, and
    notes the chip temperature (optional limit). The firmware is erased
    afterwards, also after a FAIL or a Stop.
-   Fixes from a review:
    -   PPK Idle / Full Load / Radio current: the test firmware is erased also
        after a FAIL, an error or a Stop (a radio test firmware kept
        transmitting).
    -   RAM Pattern Test: **I understand: all flash and the UICR are erased**,
        needed while "Recover the chip before writing" is on (off by default:
        saved recipes need it turned on once).
    -   GPIO Port Check example: the chip is reset also when a write or the read
        fails, and the output levels are set before the pins become outputs (no
        short pulse).
    -   32kHz Crystal(LFXO) Test: Stop is noticed during the interval between
        samples (up to 1 h before).
    -   Chip Info: a read-protected chip that cannot be identified is shown with
        its protection, so "Readback protection must be: On" can pass.
    -   BLE Link Test: a link whose version exchange gets no answer is
        disconnected, the exchange's status is checked, and a link that comes up
        while the connection is cancelled is disconnected too.
    -   DTM TX: a FAIL summary says PER > limit, not <=.
-   32kHz Crystal(LFXO), 32MHz Crystal(HFXO) and 32kHz RC(LFRC) Calibration
    Test: **I understand: the firmware on the chip is replaced**, off by
    default, as on the PPK cards. Until it is on the card refuses to run without
    touching the chip, and its summary says NOT CONFIRMED. Saved recipes with
    these cards need it turned on once.
-   **32kHz RC(LFRC) Calibration Test** (Clock group), for boards without a 32
    kHz crystal: the LFRC offset against the HFXO before calibration, the
    calibration itself (TASKS_CAL -> EVENTS_DONE), then the calibrated offset
    over a few windows against the series accuracy (nRF52 ±500 ppm, nRF5340 /
    nRF54L ±250 ppm) and its drift, drawn on the offset scale.
-   The nRF54L Series is the default chip of every card with a Device setting
    (32kHz / 32MHz Crystal, UICR Write / Read) and of the GPIO Port Check
    example (nRF54L15 P1, with a choice of the nRF54L, nRF5340 or nRF52 GPIO
    registers). Saved recipes keep the chip they were made for.
-   32kHz Crystal(LFXO) Test: **Board has a 32 MHz crystal**. Off, the internal
    HF RC oscillator is the reference and the HFXO is not started: only that the
    32 kHz clock runs near 32768 Hz is checked (within ±10 %), with no ppm,
    drift or graph, as the HFXO test does with the LFRC.
-   32MHz Crystal(HFXO) Test: a log scale shows whether the 32 MHz clock is a
    crystal or an RC oscillator (tens of ppm from the 32 kHz crystal against
    thousands); the marker says which, the number stays in the log. Not drawn
    with Has LFXO off: the LFRC cannot tell them apart.
-   32kHz Crystal(LFXO) Test: the frequency offset is drawn on a scale with 0 in
    the middle and the ±limit band (every sample as a dot when there are
    several), in the result and in the PDF report.
-   The app is shown as **Test Assist Framework**. The package id, the install folder,
    extra-cards and saved settings stay the same.
-   **PMIC SHPHLD Pass-through** and **PMIC Ship Mode** cards (new group PMIC),
    for the nPM1012 tests of a production flow with a Factory Test firmware: the
    jig drives SHPHLD with a helper Nordic board's GPIO over SWD (open drain, or
    a transistor), the DUT answers over UART; Ship mode checks the UART goes
    silent, the PPK2 Ship current, and the wake-up on SHPHLD.
-   Chip Info records the FICR DEVICEID.
-   Order warnings: a UICR Write that only locks the chip is no longer told to
    move before the Firmware Flasher (protection comes last).
-   BLE Link Test: **Program the dongle...** under HCI dongle port: programs an
    nRF52840 Dongle in its bootloader with the bundled hci_uart DFU package (the
    launcher's nrfutil, Nordic USB DFU; never the PPK2, which has DFU too) after
    a confirmation, then sets the port to the dongle when it is back. Settings
    can have such a button (`action`). The package
    (nrf52840dongle_hci_uart_dfu.zip) is included; the Programmer app rejected
    the .hex on a dongle (InitCommandInvalid).
-   RECIPE slots in pages of five, as in the nPM Tester app: ‹ › change the
    page, **+** adds a page of empty slots (up to 20 pages), **−** removes the
    page shown (asks first when it has recipes); the pages are kept between
    launches.
-   **BLE Link Test** card (RF): production connectivity check with an nRF52840
    Dongle over HCI (a minimal host in the app; the dongle runs Zephyr's
    hci_uart, included as dk_firmwares/hci_uart): advertising reports of the DUT
    and their median RSSI, then connection, LL version exchange, connection
    RSSI, hold and disconnect. No pairing. DUT found by name, address or FICR
    (SWD). Not yet checked on hardware.
-   DASHBOARD: the ↑ / ↓ buttons of the steps are gone; steps are reordered by
    dragging them.
-   Test Environment: **Open in window** (next to the heading) shows the diagram
    in a window of its own, kept up to date as the sequence changes, as in the
    nPM Tester app; the button reads **Show window** while it is open, and the
    window closes with the app.
-   **Firmware Reader** card (Setup): reads the firmware back over SWD and saves
    it as Intel HEX (one file, erased blocks left out) or binary (one file per
    region): the flash (both nRF5340 cores) and optionally the UICR; flash
    SHA-256 reported and optionally checked against an expected value. Refuses a
    read-protected chip. Not yet checked on hardware.
-   New setting type `folder`: a folder path with **Browse**, which opens Finder
    / Explorer to pick (or create) a folder; Firmware Reader uses it for its
    output folder. Settings can show grey example text (`placeholder`).
-   Custom cards with an AI agent: `extra-cards/AGENTS.md` (rules, SWD timing,
    checks, hand-over) and `extra-cards/taxel-api.d.ts` (the exact types of a
    card and of every helper, checked against the app by a test). Both are
    replaced on every install so they match the installed version; the user's
    own cards are kept as before.
-   README tab: the card guides (en, ko, zh, ja) have a "With an AI agent"
    section; its AGENTS.md link opens the file in the tab, the taxel-api.d.ts
    link shows the file in its folder.
-   README tab: **Export AI agent docs...** (instead of Save as README.md)
    writes README.md (the guide in the language shown, its links to the other
    two files fixed), AGENTS.md and taxel-api.d.ts into a folder you choose, to
    hand to an AI agent; it asks before overwriting.
-   Card list: a card can be in several groups (`group: ['Setup', 'Current']`);
    PPK2 Interface Config is under Setup and Current.

## 1.3.0

-   **32MHz Crystal(HFXO) Test** card: checks the 32 MHz crystal over SWD on
    nRF52, nRF5340 and nRF54L. A small firmware starts the HFXO and times the
    STARTED event on the chip (HFXODEBOUNCE shown on nRF52820/833/840); a
    frequency check against the 32 kHz crystal, with a fixed limit and no ppm
    setting or ppm result, confirms that the chip runs on the crystal and not on
    the internal RC (Clock source); boards without a 32 kHz crystal use the
    internal LFRC (the crystal is then confirmed by HFCLKSTAT only); optional
    internal load capacitors (nRF5340, nRF54L, with the FICR.XOSC32MTRIM trim).
    Not yet checked on hardware.
-   32kHz Crystal(LFXO) Test: a Clock source result tells whether the crystal
    was confirmed by the frequency or only by LFCLKSTAT.
-   The two crystal tests share the crystal settings of the board (the load
    capacitors of both crystals, as the product sets them): the LFXO test now
    also sets the HFXO's capacitors, which pull its reference; both log what
    they set; **Apply all** next to them copies the device and all crystal
    settings to the other crystal test. Recipes with the earlier settings are
    converted when loaded.
-   The LFXO test shows ppm and Hz only with the decimals the measurement has
    (nRF54L, 1 s window: whole ppm); a drift below the resolution reads "< 1
    ppm", not 0.00. The polled nRF54L start-up reads "≤ … (polled over SWD)".
-   Card list: **group chips** above it (All, Setup, Current, RF, Clock, Memory,
    UICR, Custom, with how many cards each), as in the ATCMDer app; a chip shows
    only its group, together with the search; remembered. A custom card names
    its group with `group` (default Custom).
-   DASHBOARD: the card list and the sequence are two panels; the **‹** tab
    between them folds the card list away so the sequence gets the whole width
    (**›** brings it back; remembered).
-   Card settings no longer run out of the page in a small window: the
    description is cut to two lines (one in a low window, full text as a
    tooltip) and the settings scroll.
-   The LFXO and HFXO tests share one measurement routine.

## 1.2.0

-   **32kHz Crystal(LFXO) Test** card (port of `lfclk_drift_check`, without the
    UART log): programs a firmware that starts nothing and checks over SWD that
    the LFXO starts (LFCLKSTARTED, LFCLKSTAT = LFXO running) within a maximum
    start-up time, and its frequency offset (ppm, over a 1 to 60 s window, limit
    +-50 ppm by default), measured by the chip against the HFXO: nRF52 and
    nRF5340 a 16 MHz timer captured at RTC ticks (PPI/DPPI; start-up time too);
    nRF54L, which has no RTC, the GRTC (1 MHz from the LFCLK) captured at the
    ends of an exact TIMER20 window through DPPIC20, as lfxo_drift_sanity_check
    compares k_cycle_get_32() with TIMER20 (start-up time polled; 1 ppm
    resolution per second of window). Load capacitors: nRF5340 external / 6 / 7
    / 9 pF, nRF54L external or 4 to 18 pF internal. **Drift**: several samples,
    with an interval between them if wanted, each within the ppm limit, and
    optionally a maximum drift (max - min); the samples, min/max and
    first-to-last change are in the result. No UART. Not yet checked on
    hardware.
-   **UICR Write** card: writes product data (hex words or text) and
    configuration registers into the UICR over SWD. A **Device** setting
    (nRF52805/810/811, nRF52820, nRF52832, nRF52833, nRF52840, nRF5340
    application or network core, nRF54L) shows only that device's configuration
    registers; the run fails if the chip found is another one. nRF54L has none
    to set (dedicated nRESET pin, NFC pads set by the firmware, no VDDH):
    product data only. Product data goes to CUSTOMER[0..31] on nRF52 and the
    nRF5340 network core, OTP[0..191] on the nRF5340 application core,
    OTP[0..319] on nRF54L (288 and up are free of the SDK). Each configuration
    register has its own choice, "Don't change" by default: PSELRESET (nRESET
    pin; P0.18 or P0.21 is picked from the chip), NFCPINS (as GPIO), REGOUT0 and
    VREGHVOUT (the VDD voltage, only for a board that supplies the chip on VDDH;
    no effect with the usual VDD supply), HFXOCNT (0 to 255). Words already
    holding the value are skipped; a word holding another value fails the card
    before anything is written. Everything is read back; the chip is reset
    afterwards. The protection words are not offered. With Secure AP-Protect on
    (e.g. a TF-M firmware built with CONFIG_NRF_SECURE_APPROTECT_LOCK) the UICR,
    which is in the secure domain, cannot be reached: the card says so and what
    to do.
-   A UICR Write step after a Firmware Flasher step gets a warning on the
    DASHBOARD and in the Test Environment: that firmware may lock the secure
    domain before the UICR is written.
-   UICR Write **Lock after writing**: APPROTECT or SECUREAPPROTECT (not on
    nRF52) as the last step, after the write, the read-back and the reset, with
    a confirmation switch; locking alone, with nothing to write, works too. The
    lock is set through nrfutil (the right way for each chip) and checked. A
    debugger card after such a step gets a warning (not Recover Device, nor a
    UICR Read that only checks the lock).
-   **UICR Read** card: reads the UICR of the chosen Device and checks the
    protection (any / open / locked), product data (hex words or text) and
    configuration registers against expected values ("Don't check" by default);
    without expected values it only reports what it reads, and every
    configuration register of the chip is reported. A locked chip cannot be
    read: only the protection is checked then.
-   **Built-in recipes** in the five slots: RF PERFORMANCE TEST, RF CURRENT
    MEASUREMENT, MEMORY TEST, IDLE CURRENT MEASUREMENT and FULL VALIDATION
    (src/recipes). They come without serial numbers, ports or files. A first
    launch starts with them; a dashboard saved before the slots keeps slot 1 and
    gets the built-in recipes in the others. **Restore Built-in Recipes** puts
    them back in every slot.
-   **Slot menu**: the ⋯ button that appears on a slot under the mouse offers
    Rename, Import... (into that slot, after a confirmation if it has a recipe),
    Export... (that slot's recipe), Duplicate to Empty Slot, Restore Built-in
    (that slot only) and Clear Slot. The Import.../Export... buttons and the
    recipe name field of the side panel are gone.
-   A slot is renamed in place: double-click it, click the name of the slot
    shown, or Rename in its menu (Enter keeps the name, Escape does not).

## 1.1.2

-   **Five RECIPE slots** in the side panel. Each keeps its own recipe (name,
    cards and their settings); a click shows that slot's recipe on the DASHBOARD
    and keeps the current one in its slot. Import... loads into the slot shown.
    Each slot keeps its cards' results; the options (mock, stop on failure,
    repeat) are shared. What was on screen before goes to slot 1.
-   The pass/fail count next to the recipe name belongs to the slot: another
    slot shows its own (none if it has not run), and coming back shows this
    one's again. Import... and Remove All Test Cards clear it. A run clears only
    its own cards' results.

## 1.1.1

-   PPK2 Interface Config in source_meter mode always turns the PPK2 output on
    (the PPK2 is the supply). "Enable power output on open" now applies only to
    ampere_meter mode and is greyed out otherwise.
-   MCU Load Current uses DC/DC by default, like Idle Current and Radio TX/RX
    Current (it was LDO). A saved card keeps its own setting.

## 1.1.0

### Settings

-   **DTM Interface Config removed**: the DTM cards (DTM Transmitter/Receiver
    Test, DTM TX/RX Current) set their own Test Target port, baudrate and
    DTR/RTS, and the cards with a companion their own Companion port and
    baudrate. **Apply all** next to a port copies it (with its baudrate) to
    every other card that has that port. A recipe or saved dashboard with the
    old card gives its ports to every DTM card that has none and drops it. The
    Test Environment picture warns when DTM cards use different ports; a custom
    card's `openSerial` without a port uses the first DTM card's Test Target.

-   Each card shows only its main settings; **More settings... (n)** shows the
    rest (sampling, timing, regulator, start-up and repeat settings and the
    like), and tells how many of the hidden ones are not the default. Card
    authors choose with `basic: [...]` on the card or `advanced: true` on a
    setting (docs/WRITING_CARDS.md).
-   The card under the mouse in the card list is outlined.

### New cards

-   **Radio TX Current / Radio RX Current**: program a generated firmware that
    only keeps the radio transmitting (255 byte packets back to back) or
    listening, the CPU asleep, and measure the current with the PPK2. No DTM
    firmware, UART or companion. nRF52 and nRF54L (the nRF5340 radio is on the
    network core). "Radio on" off gives a baseline without the radio.
-   **Recover Device**: `nrfutil device recover` (whole device or one nRF5340
    core) after a confirmation.

### Idle Current

-   Takes the debugger serial number and, by default, programs a minimal idle
    firmware first: System ON idle (CPU in WFI) or System OFF, LDO or DC/DC.
-   **Firmware to Measure**: the minimal firmware, an external `.hex`, or the
    firmware on the chip as it is (old recipes keep measuring as it is).
-   nRF54L05/10/15: only the first 32 kB of RAM powered in System ON (5.2 -> 3.5
    uA on an nRF54L15 DK), no RAM retained in System OFF; data sheet sleep
    current shown for nRF54L15/L10/L05.
-   Optional reset before measuring (off by default): a reset through the
    debugger puts the chip in Debug Interface mode, where System OFF is only
    emulated; never sent for System OFF with the minimal firmware.
-   Settings that do not apply are greyed out (new `enabledWhen` for criteria).

### Debugger serial number

-   Apply all is back next to the Debugger Serial Number: it fills every other
    card that needs a debugger, and in DTM Interface Config only the Test Target
    Port (the debugger's DTM port), never the companion.

### Current measurements on nRF54L

-   The voltage glitch detector (GLITCHDET.CONFIG, 0x5004B5A0; first taken for
    an RRAMC setting) is on after reset on nRF54L05/10/15 and costs about 0.79
    mA in every state (System ON idle 794 uA instead of 5 uA). Nordic's startup
    code turns it off; the generated test firmwares do the same, and the MCU
    load, radio, idle, firmware flasher, flash pattern and recover cards turn it
    off over SWD after programming. Measured on an nRF54L15 DK: System ON idle
    3.5 uA, radio RX 3.37 mA (data sheet 3.4 mA), radio TX 0 dBm 5.32 mA (data
    sheet 4.8 mA; the Nordic DTM firmware reads the same), System OFF 0.70 uA on
    a v1.0.0 DK with an nRF54L15 rev 2 (data sheet 0.7 uA; Nordic's
    peripheral_power_profiling sample: 1.09 uA). An older v0.9.2 DK with a rev 1
    chip read 6 uA (refresh spikes every 47-49 ms instead of 100-200 ms), and
    the sample did not reach System OFF there in a scripted run.
-   Nordic start-up settings for every family the test firmwares support (Idle,
    Radio, MCU Load): nRF52 (system_nrf52.c errata and APPROTECT from UICR) and
    nRF5340 application core (errata, FICR trims, APPROTECT from UICR) besides
    nRF54L. Each erratum is applied only on its revisions, read from FICR at run
    time like SystemInit; the table comes from the MDK errata headers
    (tools/extract_errata.py). The MCU Load card applies them too and shows them
    as "Start-up Settings".
-   nRF54LS05 (no TrustZone): its peripherals are at 0x4xxxxxxx; the test
    firmwares and the RAM Pattern Test used the 0x5xxxxxxx addresses. RAM
    Pattern Test also knows the nRF52820 RAM power registers.
-   docs/NEW_CHIP_CHECKLIST.ko.md: what to check and add for a new IC.
-   nRF54LM20 (also LV10/LC10): the start-up settings and the glitch detector
    use this chip's addresses (RRAMC/GLITCHDET 0x5004E000, TAMPC 0x500EF000, KMU
    started and waited on); before, the nRF54L15 addresses were written, so the
    glitch detector stayed on (System ON idle about 3.97 mA) and the debug
    access closed at every power cycle. The Idle Current RAM option and the data
    sheet values now cover it too. Measured on an nRF54LM20 DK (LM20B ENGB):
    System OFF 0.89 uA (data sheet 0.7), System ON idle 1.29 uA with the first
    RAM section (1.1), 4.9 uA with all 512 KB (4.0).
-   The generated nRF54L test firmwares do what Nordic's SystemInit does first
    (errata workarounds by revision, RRAM off in idle, factory trims, APPROTECT
    signals): "Apply Nordic start-up settings".

### DTM

-   PER with two decimals, the expected packet count from the measured listening
    window, a warning when the 15-bit packet counter is full; PER limits step by
    1 and take decimals.

### Other

-   "MCU Full Load Current" renamed to **MCU Load Current** (same card id).

## 1.0.0

-   Initial port of the Python/PySide6 test tool to an nRF Connect for Desktop
    app.
-   SUMMARY tab (Brief / Detail, Save brief), DASHBOARD group with Remove All
    Test Cards, DTM firmware images in `dk_firmwares/dtm/`, optional recover
    before the Flash/RAM pattern tests, nRF5340 and nRF54L data sheet comparison
    for MCU Load Current.
