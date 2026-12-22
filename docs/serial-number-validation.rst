========================
Serial number validation
========================


The Compaq Presario 4800 Quick Restore CD requires a serial number before allowing installation.
``QR.EXE`` (unpacked as ``QRU.EXE``) handles the entire user-facing flow: language selection, serial
number entry, model verification, and orchestrating the restore via ``QROVL.EXE``.

Overall Program Flow
====================

``QR.EXE`` progresses through a series of named internal functions, visible as debug strings in the
unpacked ``QRU.EXE``:

::

   discovery_phase()
     ├── Hardware detection (System ID, memory, disk geometry)
     ├── ReadMachineDatFile()     -- read MAP\MACHINE.DAT
     └── UIA lookup on disk       -- read Compaq UIA from track 0 / last cylinder

   ProgramLanguageSelection()     -- user picks UI language (10+ languages)
   SoftwareLanguageSelection()    -- user picks software language
   SoftwareLanguageVerification() -- confirm language choice
   GetModelTable()                -- parse MAP\BOMID.TXT into memory
   DisplaySerialScreen()          -- prompt for 12-digit serial number
   ModelSelection()               -- user selects model (if multiple in BOMID.TXT)
   ModelVerification()            -- confirm selected model
   ManufMode()                    -- SkuNumber lookup, BOMID cross-check
   CompareIDFromSystemSavToUIA()  -- compare C:\SYSTEM.SAV\BOMID against UIA
   WriteLogFile()                 -- write A:\DASHLOG.TXT
     └── QROVL.EXE               -- execute SCP script (partition, format, unzip)

Serial Number Entry
===================

``DisplaySerialScreen()`` presents a multilingual input screen:

   **Serial Number Entry**

   The serial number is located either on the side of your computer or on the back panel of the
   computer. The serial number is printed on a special label. Please type your serial number, then
   press ENTER.

The input handler uses BIOS keyboard scan codes (``INT 16h``) rather than ASCII values. **Only the
numeric keypad produces recognised digit input;** the top-row number keys are not accepted. In a
virtual machine where the host keyboard may not have a physical numpad, use the guest OS on-screen
keyboard if one is available.

The serial number must satisfy two format constraints:

1. **Exactly 12 characters.** Shorter input triggers: "The serial number should be 12 digits. Please
   check the number and complete the entry."

2. **Alphanumeric only (a-z, A-Z, 0-9).** Non-alphanumeric input triggers: "Please enter only
   alphanumeric values (A-Z, a-z, and 0-9)".

After entry, a ``Serial Number Confirmation`` screen displays the value and asks the user to confirm
with Yes/No:

   You have entered \_\_\_\_\_\_\_\_\_\_\_\_ for the computer's serial number. If the value is
   correct, select Yes to continue. Otherwise, select No to re-enter the number.

Debug output from the input handler shows the keystroke processing:

::

     DisplaySerialScreen()
       key=%02Xh, buffer=|%s|
     Serial#, needs to be 12 digits (Message6)
     serial# warning: warning, only a-z,A-Z, 0-9

Data Files
==========

.. _mapmachinedat:

``MAP/MACHINE.DAT``
-------------------

Maps System IDs (from INT 15h hardware detection) to system parameters:

::

   000 00
   FFF 00

``ReadMachineDatFile()`` looks up the detected System ID. If no match is found, it falls back to
default values (``000h`` or ``FFFh``). The parameters control features like the F10 diagnostics
partition, hibernation partition, and whether UIA is stored on track 0.

.. _mapbomidtxt:

``MAP/BOMID.TXT``
-----------------

A CSV file mapping machine identities to restore configurations. Each row has 9 quoted fields:

::

   "BNZ6","PRESARIO","MODEL","4808","ENGLISH","286500-003","80108","80108.scp","XXXXXX-XXX"
   "BNG2","PRESARIO","MODEL","4816","ENGLISH","286100-003","80108","80108.scp","XXXXXX-XXX"

===== ============== ============================================
Field Example        Meaning
===== ============== ============================================
1     ``BNZ6``       BOMID -- Compaq Bill of Materials identifier
2     ``PRESARIO``   Product family
3     ``MODEL``      Entry type
4     ``4808``       Model number
5     ``ENGLISH``    Language
6     ``286500-003`` CD part number (Compaq spare part)
7     ``80108``      Image ID (index into ``IMAGES.TAB``)
8     ``80108.scp``  SCP script filename
9     ``XXXXXX-XXX`` Serial number mask (``X`` = wildcard)
===== ============== ============================================

``GetModelTable()`` reads this file from ``A:\MAP\BOMID.TXT`` (floppy) or ``X:\MAP\BOMID.TXT``
(CD-ROM), parsing it into an internal array. If the file cannot be opened or the array is exceeded,
the restore aborts.

.. _imagestab:

``IMAGES.TAB``
--------------

Maps language regions to SCP files and CD volume labels:

::

   "USA"      "80108.scp"  "IMGLBL80108"

``GetSoftwareLanguageTable()`` reads this from the CD-ROM. The volume label ``IMGLBL80108`` is used
to verify the correct CD is inserted.

UIA (User Installable Area)
===========================

The UIA is a Compaq-proprietary data structure stored in hidden sectors of the hard disk. ``QR.EXE``
looks for it in two locations:

1. **Track 0** (cylinder 0, head 0) -- primary location.
2. **Last cylinder** -- fallback if track 0 has a bad signature.

The UIA contains four identity fields:

========== ============================================
Field      Purpose
========== ============================================
Serial#    Machine serial number (from factory)
ConfigCode Hardware configuration code
SkuNumber  Stock-keeping unit identifier
Bomid      Bill of Materials identifier (e.g. ``BNZ6``)
========== ============================================

The UIA is validated by a signature field. If the signature is bad on both locations, the restore
fails:

::

     **UIA signature field is BAD on cyl 0.
     **UIA signature field is BAD on last cyl - no UIA found at all.

On success, the UIA contents are logged:

::

       UIA reports Serial#, ConfigCode, SkuNumber, Bomid are:
                 %s, %s,    %s, %s

``UIABOMWR.EXE`` (version 1.2) is the companion tool that writes UIA and BOMID data to disk sectors
during manufacturing.

Model Matching
--------------

After reading the UIA and BOMID.TXT, ``ManufMode()`` performs a two-tier lookup:

Tier 1: SkuNumber Lookup
------------------------

The UIA's ``SkuNumber`` is matched against BOMID.TXT entries:

::

       performing lookup by SkuNumber...
       found matching SkuNumber

If a match is found, the UIA's ``Bomid`` is cross-checked against the matching BOMID.TXT row. A
mismatch is fatal:

::

   **ABORTING: BOMID in UIA does NOT match the selected entry from BOMID.TXT

If no SkuNumber match exists at all:

::

   **ABORTING - no matches to SkuNumber found

Tier 2: ConfigCode Fallback
---------------------------

``CompareIDFromSystemSavToUIA()`` attempts a fallback lookup by ``ConfigCode`` instead of ``Bomid``:

::

     performing lookup by ConfigCode not by BOMID...

It also tries to read the BOMID from a previous installation at ``C:\SYSTEM.SAV\BOMID`` and compare
it against the UIA. This handles the case where a machine has been restored before and the drive
already has identity data.

Failure: Wrong CD
-----------------

If the entered serial and UIA match a valid Compaq model, but one that belongs to a *different*
recovery CD, ``WrongCD()`` displays:

   The serial number you entered is supported by the following QuickRestore CD part numbers: Please
   contact your Compaq authorized dealer, reseller, or service provider.

Failure: Not Supported
----------------------

If no match is found in any table:

   The serial number you entered is not supported by QuickRestore. Select YES to re-enter the serial
   number or NO to quit QuickRestore.

Logging
-------

``WriteLogFile()`` writes ``A:\DASHLOG.TXT`` (on the boot floppy) with a timestamped record of the
restore:

::

   #SN    <serial_number>
   #PASS                          (or #FAIL 000X.000)
   #SKU   <sku_number>
   #SWBOM <software_bom>
   #SIZE  <disk_size_in_MB>
   #SURROGATESN <surrogate_serial>
   #START <mm/dd/yy HH:MM:SS>
   #END   <mm/dd/yy HH:MM:SS>

Valid Serial Numbers
====================

On this CD, the BOMID.TXT serial mask for both supported models is ``XXXXXX-XXX`` (all ``X``
wildcards), meaning the serial number text itself is not restrictively pattern-matched. **Any
12-character alphanumeric string passes format validation.**

The actual gate is the UIA-to-BOMID matching: the SkuNumber in the hard disk's UIA sector must
correspond to a row in BOMID.TXT. On original Compaq Presario 4808/4816 hardware, the UIA was
written at the factory by ``UIABOMWR.EXE`` and would contain the correct SkuNumber.

To bypass the serial prompt entirely on non-Compaq hardware (where no UIA exists), the restore must
handle the "no UIA found" error path. See the computer check bypass in ``computer-check.md`` for the
prerequisite Compaq identity check bypass.

Example Serial Numbers
----------------------

Compaq Presario serial numbers from this era (1997) were 10-character strings in the format
``AAAA BBCCCC`` printed on a white label, for example:

- ``6831BYZ2345`` (Presario 4808)
- ``6831BNG2001`` (Presario 4816)

The ``DisplaySerialScreen()`` function requires exactly 12 alphanumeric characters. The discrepancy
between the 10-character physical label format and the 12-character input field suggests that the
serial may have been zero-padded or included a prefix/suffix not printed on all labels. In practice,
entering any 12-character alphanumeric string (e.g. ``6831BYZ23450``) will pass format validation on
this CD.

.. _patching-qrexe-to-accept-any-serial-number:

Patching QR.EXE to Accept Any Serial Number
===========================================

After bypassing the Compaq hardware check (see ``computer-check.md``), ``QR.EXE`` still enforces
serial number validation and UIA-to-BOMID matching. On non-Compaq hardware (or a disk without a
factory UIA), the entered serial will never match and the program displays "The serial number you
entered is not supported by QuickRestore." These patches make any 12-character alphanumeric serial
pass validation so the restore proceeds normally through all screens.

Prerequisites
-------------

1. **Unpack QR.EXE.** The shipped ``QR.EXE`` is PKLITE-compressed. Unpack with
   ``deark -m pklite QR.EXE`` (produces ``output.000.exe``, rename to ``QRU.EXE``). All patch
   offsets refer to the **unpacked** 263,536-byte file. After patching, recompress with UPX and
   replace the original ``QR.EXE`` in the boot image.

2. **Bypass the Compaq check first.** Comment out ``CPQZ.EXE`` in ``CPQR.BAT`` (see CPQR.BAT
   modification below) so that ``QR.EXE`` is actually invoked on non-Compaq hardware.

Where serial validation happens
-------------------------------

Function names like ``FUN_164b_13de`` are Ghidra auto-generated identifiers in the format
``FUN_segment_offset`` (hex segment:offset in the 16-bit DOS memory model).

Serial validation occurs in two places:

1. ``FUN_164b_13de`` **(serial entry screen, ~1187 lines of decompiled C).** This function draws the
   serial input field, accepts keyboard input, then calls ``FUN_14f4_02e6`` to validate the entered
   serial against a CSV data file on the CD. ``FUN_14f4_02e6`` opens the data file with ``fopen``,
   reads lines, and compares a quoted field against the entered serial using ``strcmp``
   (``FUN_1be8_5380``). If no record matches, it returns 0 and the caller shows "The serial number
   you entered is not supported."

2. **MAIN do-while loop (after ``FUN_164b_13de`` returns).** A secondary loop searches a BOM table
   at DS offset ``0x11C4`` (populated from ``BOMID.TXT``) for a matching serial. If no match is
   found, the same "not supported" screen is displayed and the loop repeats.

Binary Patches
--------------

Six code patches applied to the unpacked ``QRU.EXE`` (MZ header = ``0x3A10`` bytes; all file offsets
= LM offset + ``0x3A10``). The original ``QR.EXE`` is PKLITE-compressed; unpack with
``deark -m pklite QR.EXE`` to produce the 263,536-byte unpacked executable. After patching,
recompress with UPX.

= =========== ========== ========= ========= ============================================
# File offset LM offset  Original  Patched   Effect
= =========== ========== ========= ========= ============================================
1 ``0x4B84``  ``0x1174`` ``74 03`` ``EB 03`` Skip SkuNumber abort in ``ManufMode()``
2 ``0x4BAF``  ``0x119F`` ``75 03`` ``90 90`` Skip BOMID mismatch abort in ``ManufMode()``
3 ``0x5965``  ``0x1F55`` ``74 03`` ``EB 03`` Force first BOM table match in MAIN loop
4 ``0x5984``  ``0x1F74`` ``74 03`` ``90 90`` Never show "not supported" screen
5 ``0x59BB``  ``0x1FAB`` ``75 03`` ``EB 03`` Always exit serial do-while loop
6 ``0x8EC9``  ``0x54B9`` ``74 03`` ``EB 03`` Force all CSV serial records to match
= =========== ========== ========= ========= ============================================

.. _patch-1-manufmode--skip-skunumber-abort:

Patch 1: ManufMode — skip SkuNumber abort
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``ManufMode()`` calls ``FUN_14f4_02e6`` to look up the UIA's SkuNumber in BOMID.TXT. If the return
value is not 1, the program aborts. This patch converts the conditional jump into an unconditional
one so the abort path is never taken.

::

     ; FUN_14f4_02e6(SkuNumber) returns match count in AX
     1169  9A E602 F404      call  0x4f4:0x2e6
     116E  83 C4 06          add   sp, 0x6
     1171  3D 0100           cmp   ax, 0x1
   - 1174  74 03             jz    0x1179          ; original: skip abort if match
   + 1174  EB 03             jmp   0x1179          ; patched: always skip abort
     1176  E9 6600           jmp   0x11df          ; abort path
     1179  B8 EA03           mov   ax, 0x3ea       ; continue normally

.. _patch-2-manufmode--skip-bomid-mismatch-abort:

Patch 2: ManufMode — skip BOMID mismatch abort
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After the SkuNumber lookup succeeds, ``ManufMode()`` cross-checks the UIA's BOMID against the
matching BOMID.TXT row. A mismatch calls ``exit(0)``. This patch NOPs the conditional so execution
always falls through.

::

     ; strcmp(UIA_BOMID, BOMID_TXT_entry) returns result in AX
     119C  3D 0000           cmp   ax, 0x0
   - 119F  75 03             jnz   0x11a4          ; original: skip abort if match
   + 119F  90                nop                   ; patched: fall through
   + 11A0  90                nop
     11A1  E9 3800           jmp   0x11dc          ; abort path (now always taken → continue)
     11A4  B8 0704           mov   ax, 0x407

.. _patch-3-main-do-while--force-first-bom-table-match:

Patch 3: MAIN do-while — force first BOM table match
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After the serial entry screen returns, MAIN iterates the BOM table comparing each entry's serial
field via ``strcmp`` (``FUN_1be8_5380``). This patch forces the comparison to always report a match
on the first entry.

::

     ; strcmp(entered_serial, BOM_table_entry_serial)
     1F4A  9A 8053 E80B      call  0xbe8:0x5380
     1F4F  83 C4 08          add   sp, 0x8
     1F52  3D 0000           cmp   ax, 0x0
   - 1F55  74 03             jz    0x1f5a          ; original: jump if match
   + 1F55  EB 03             jmp   0x1f5a          ; patched: always match
     1F57  E9 0300           jmp   0x1f5d          ; no-match path
     1F5A  E9 0300           jmp   0x1f60          ; match path

.. _patch-4-main-do-while--never-show-not-supported-screen:

Patch 4: MAIN do-while — never show "not supported" screen
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After the BOM table loop, MAIN checks a flag at ``DS:[BX+0x11C4]``. If zero (no match found), it
displays the "serial number not supported" screen. This patch NOPs the conditional so the error
screen is never reached.

::

     ; Check BOM match flag
     1F6B  26 8A87 C411      mov   al, [es:bx+0x11c4]
     1F70  98                cbw
     1F71  3D 0000           cmp   ax, 0x0
   - 1F74  74 03             jz    0x1f79          ; original: show error if no match
   + 1F74  90                nop                   ; patched: never show error
   + 1F75  90                nop
     1F76  E9 1E00           jmp   0x1f97          ; continue to model processing
     1F79  B8 B008           mov   ax, 0x8b0       ; "not supported" screen

.. _patch-5-main-do-while--always-exit-loop:

Patch 5: MAIN do-while — always exit loop
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

At the bottom of MAIN's serial do-while loop, this conditional controls whether to loop back for
another serial entry attempt. The patch forces an unconditional exit so the loop runs exactly once.

::

     ; Check BOM match flag (same field as patch 4)
     1FA2  26 8A87 C411      mov   al, [es:bx+0x11c4]
     1FA7  98                cbw
     1FA8  3D 0000           cmp   ax, 0x0
   - 1FAB  75 03             jnz   0x1fb0          ; original: exit loop if match
   + 1FAB  EB 03             jmp   0x1fb0          ; patched: always exit loop
     1FAD  E9 D6FE           jmp   0x1e86          ; loop back to serial entry
     1FB0  9A AA26 0000      call  0x0:0x26aa      ; process match

.. _patch-6-fun_14f4_02e6--force-csv-serial-match:

Patch 6: FUN_14f4_02e6 — force CSV serial match
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``FUN_14f4_02e6`` reads the CSV data file line by line, extracts a quoted serial field, and calls
``strcmp`` (``FUN_1be8_5380``) against the user's input. If no line matches, it returns 0 (failure).
This patch forces every record to match, so all BOM table entries are loaded regardless of what
serial was entered.

::

     ; strcmp(csv_serial_field, entered_serial)
     54AE  9A 8053 E80B      call  0xbe8:0x5380
     54B3  83 C4 08          add   sp, 0x8
     54B6  3D 0000           cmp   ax, 0x0
   - 54B9  74 03             jz    0x54be          ; original: jump if match
   + 54B9  EB 03             jmp   0x54be          ; patched: always match
     54BB  E9 CF00           jmp   0x558d          ; skip-record path
     54BE  C7 46FC 0000      mov   word [bp-0x4], 0x0

How the patches interact
~~~~~~~~~~~~~~~~~~~~~~~~

The program flow with all patches applied:

1.  ``discovery_phase()`` runs (hardware detection, UIA lookup — fails harmlessly on non-Compaq).
2.  ``ProgramLanguageSelection()`` / ``SoftwareLanguageSelection()`` run normally — user picks a
    language.
3.  ``FUN_164b_13de`` displays the serial number entry screen. Typing a single digit on the
    **numeric keypad** (top-row number keys are not accepted) immediately advances to the Software
    Selection screen.
4.  ``FUN_14f4_02e6`` opens the CSV data file and iterates through records. **Patch 6** forces the
    string comparison to always succeed, so every record is loaded into the model table regardless
    of the entered serial. The function returns 1 (success).
5.  ``FUN_164b_2fca`` and ``FUN_164b_35de`` process the matched data (model selection, SCP script
    setup). The serial entry function returns success.
6.  MAIN's do-while loop runs. **Patch 3** forces the BOM table comparison to match the first entry.
    **Patch 4** prevents the "not supported" screen from ever displaying. **Patch 5** forces the
    loop to exit.
7.  ``FUN_1000_26aa`` processes the match. The "Important Notice" screen (``FUN_164b_120c``) is
    displayed — user selects "Yes" to continue.
8.  ``RestoreFiles`` (``FUN_1000_32d6``) runs. ``ManufMode()`` is called if applicable; **patches
    1--2** neutralise both abort paths.
9.  The restore proceeds: partitioning, formatting, and file extraction via ``QROVL.EXE``.
10. The progress bar reaches 100% and the program appears to hang. This is normal — ``QR.EXE``
    displays a hidden "restart notice" prompt or runs post-restore batch commands that produce DOS
    errors ("Invalid directory", "Directory already exists", "Bad command or file name") because
    certain tools (``PHD1_1.EXE``, ``PARTABLE.EXE``) are present on the original Compaq hardware but
    not needed for the restore itself. **Wait at least 30 seconds after reaching 100%**, then eject
    the disc and reset the system. Windows 95 should boot from the hard disk.

Applying the patches
--------------------

.. code:: python

   import shutil

   shutil.copy2("QRU.EXE.bak", "QRU.EXE")
   with open("QRU.EXE", "r+b") as f:
       data = bytearray(f.read())

       # Patch 1: ManufMode — skip SkuNumber abort
       assert data[0x4B84] == 0x74; data[0x4B84] = 0xEB

       # Patch 2: ManufMode — skip BOMID mismatch abort
       assert data[0x4BAF:0x4BB1] == bytes([0x75, 0x03])
       data[0x4BAF:0x4BB1] = bytes([0x90, 0x90])

       # Patch 3: MAIN do-while — force first BOM table match
       assert data[0x5965] == 0x74; data[0x5965] = 0xEB

       # Patch 4: MAIN do-while — never show "not supported" screen
       assert data[0x5984:0x5986] == bytes([0x74, 0x03])
       data[0x5984:0x5986] = bytes([0x90, 0x90])

       # Patch 5: MAIN do-while — always exit loop
       assert data[0x59BB] == 0x75; data[0x59BB] = 0xEB

       # Patch 6: FUN_14f4_02e6 — force all CSV serial records to match
       assert data[0x08EC9] == 0x74; data[0x08EC9] = 0xEB

       f.seek(0)
       f.write(data)
       f.truncate()

.. _cpqrbat-modification:

``CPQR.BAT`` modification
-------------------------

The batch file ``TOOLS\CPQR.BAT`` inside ``BOOTSECT.BIN`` must also be modified. Comment out
``CPQZ.EXE`` (the Compaq hardware identity check):

.. code:: bat

   :TST
   REM \TOOLS\CPQZ.EXE
   IF NOT ERRORLEVEL 1 GOTO AOK

The original line is ``\TOOLS\CPQZ.EXE`` (without ``REM``). On non-Compaq hardware, ``CPQZ.EXE``
sets ``ERRORLEVEL 1``, causing the batch file to fall through to the ``:CPQ`` block which runs
``CPQX.EXE`` (the "This is not a COMPAQ PC" red screen). Commenting it out with ``REM`` leaves
``ERRORLEVEL`` at 0 (its initial value after boot), so the ``IF NOT ERRORLEVEL 1`` test succeeds and
execution jumps to ``:AOK``.

.. _rebuilding-bootsectbin:

Rebuilding BOOTSECT.BIN
-----------------------

The patched ``QRU.EXE`` (263,536 bytes unpacked) is too large to fit in the 1.44 MB FAT12 floppy
image as-is (the original PKLITE-compressed ``QR.EXE`` is 100,531 bytes and the image has only ~4 KB
free). Recompress with UPX before replacing:

.. code:: bash

   upx --best --8086 -o QR_UPX.EXE QRU.EXE

This produces an ~82 KB file (smaller than the PKLITE original). Then replace ``QR.EXE`` inside the
floppy image using mtools:

.. code:: bash

   mdel -i BOOTSECT.BIN ::QR.EXE
   mcopy -i BOOTSECT.BIN QR_UPX.EXE ::QR.EXE

Verify with ``mdir -i BOOTSECT.BIN ::``.

Reconstructing the ISO
======================

The Quick Restore CD is a standard ISO 9660 image with an El Torito boot record. ``BOOTSECT.BIN`` is
both a regular file on the disc and the 1.44 MB floppy-emulation boot image. Replacing it requires
rebuilding the ISO.

.. _1-extract-the-original-iso:

1. Extract the original ISO
---------------------------

Standard tools (``7z``, ``bsdtar``, ``fuseiso``) may fail on this disc because of its ISO 9660:1999
format and embedded ZIP data. A reliable method is to read files directly from the ISO using the LBA
offsets reported by ``isoinfo``:

.. code:: python

   import subprocess, os, re

   iso_path = "Compaq Presario 4800_WAN05921Q8.bak.iso"
   dest = "iso-extract"

   result = subprocess.run(["isoinfo", "-i", iso_path, "-l"],
                           capture_output=True, text=True, timeout=60)
   text = result.stdout + result.stderr

   current_dir = "/"
   entries = []
   pat = re.compile(
       r'^([d-])\S+\s+\d+\s+\d+\s+\d+\s+(\d+)\s+'
       r'\w+\s+\d+\s+\d+\s+'
       r'\[\s*(\d+)\s+\d+\]\s+(.+)$'
   )
   for line in text.splitlines():
       if line.startswith("Directory listing of "):
           current_dir = line.split("Directory listing of ")[1].strip()
           if not current_dir.endswith("/"):
               current_dir += "/"
           continue
       m = pat.match(line)
       if not m:
           continue
       is_dir = m.group(1) == 'd'
       size, lba = int(m.group(2)), int(m.group(3))
       name = m.group(4).strip().rstrip(";1")
       if name in (".", ".."):
           continue
       entries.append((is_dir, current_dir + name, size, lba))

   os.makedirs(dest, exist_ok=True)
   for is_dir, path, size, lba in entries:
       full = os.path.join(dest, path.lstrip("/"))
       if is_dir:
           os.makedirs(full, exist_ok=True)
       else:
           os.makedirs(os.path.dirname(full), exist_ok=True)
           with open(iso_path, "rb") as iso:
               iso.seek(lba * 2048)
               data = iso.read(size)
           with open(full, "wb") as f:
               f.write(data)

.. _2-replace-bootsectbin:

2. Replace BOOTSECT.BIN
-----------------------

Copy the patched floppy image into the extracted tree:

.. code:: bash

   cp BOOTSECT.BIN iso-extract/BOOTSECT.BIN

.. _3-build-the-new-iso:

3. Build the new ISO
--------------------

The original disc uses ISO 9660:1999 (``-iso-level 4``), no Joliet, no Rock Ridge, volume ID
``WAN05921Q8``, and El Torito 1.44 MB floppy-emulation boot from ``BOOTSECT.BIN``. **Do not** use
``-no-emul-boot`` or ``-boot-info-table`` (the former changes the media type; the latter silently
overwrites bytes inside the boot image).

.. code:: bash

   mkisofs -V WAN05921Q8 \
           -iso-level 4 \
           -b BOOTSECT.BIN \
           -c BOOTCAT.BIN \
           -o "Compaq Presario 4800_WAN05921Q8.iso" \
           iso-extract/

Verification
------------

Check that the rebuilt ISO has the correct El Torito parameters:

.. code:: bash

   isoinfo -d -i "Compaq Presario 4800_WAN05921Q8.iso"

The output should show:

- ``Boot media 2 (1.44MB Floppy)``
- Volume ID ``WAN05921Q8``
- No Joliet, no Rock Ridge

Then verify the boot image inside the ISO contains the patched ``QR.EXE``:

.. code:: bash

   # Extract boot image LBA from the El Torito catalog, then check with mtools:
   mdir -i "Compaq Presario 4800_WAN05921Q8.iso" ::BOOTSECT.BIN
   # This won't work directly; instead mount or extract BOOTSECT.BIN and check:
   isoinfo -i "Compaq Presario 4800_WAN05921Q8.iso" -x "/BOOTSECT.BIN;1" > /tmp/bs.bin
   mdir -i /tmp/bs.bin ::QR.EXE

The ``QR.EXE`` inside should be the UPX-compressed patched version (~82 KB).

Summary
=======

The serial number screen is primarily a logging and identity-confirmation mechanism, not a
copy-protection gate. The real access control is the Compaq hardware check (``CPQZ.EXE``) and the
UIA-to-BOMID matching, which require the CD to be used on a genuine Compaq Presario with a
factory-written UIA sector. The serial number itself is format-validated (12 alphanumeric
characters) and recorded to ``DASHLOG.TXT``, but on this CD the serial mask is all wildcards, so any
properly formatted value is accepted.

With the six-patch bypass described above, the user still goes through language selection and is
presented with the serial number entry screen. However if ENTER is pressed the serial number screen
gets skipped likely due to timing issues on modern computers. Typing a single digit on the **numeric
keypad** immediately advances to the Software Selection screen (top-row number keys are not
accepted; in a VM without a physical numpad, use the guest's on-screen keyboard). All validation
checks (CSV serial matching, BOM table lookup, SkuNumber/BOMID cross-checks) are forced to succeed,
so the restore proceeds using the first BOMID.TXT entry (Presario 4808, SCP ``80108.scp``). Both
supported models on this CD share the same SCP script and image ID, so the choice is
inconsequential. The restore runs to 100%, at which point the program appears to hang. Wait at least
30 seconds, eject the CD, and reset the system. Windows 95 will boot from the hard disk.
