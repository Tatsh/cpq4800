=====================
BOOTSECT.BIN contents
=====================


The Compaq Presario 4800 Quick Restore boot image (``BOOTSECT.BIN``) is a bootable DOS filesystem
(FAT12) containing the recovery environment. When booted, it runs ``AUTOEXEC.BAT``, which invokes
``TOOLS\CPQR.BAT`` to perform Compaq machine verification and then start the QuickRestore
application (``QR.EXE``).

The listing and dates below are from ``7z -l BOOTSECT.BIN``. Paths are relative to the root of the
image.

File listing
============

+-------------------------+------------+-----------------------------------------------------------+
| Filename                | Date       | Description                                               |
+=========================+============+===========================================================+
| **Root**                |            |                                                           |
+-------------------------+------------+-----------------------------------------------------------+
| ``AUTOEXEC.BAT``        | 1997-05-30 | Boot script; runs ``TOOLS\CPQR`` with optional arguments. |
+-------------------------+------------+-----------------------------------------------------------+
| ``COMMAND.COM``         | 1996-08-24 | MS-DOS command interpreter (Windows 95 OEM).              |
+-------------------------+------------+-----------------------------------------------------------+
| ``CONFIG.SYS``          | 1997-05-22 | Loads HIMEM, EMM386, Compaq CPQDR, IDE CD driver, sets    |
|                         |            | shell.                                                    |
+-------------------------+------------+-----------------------------------------------------------+
| ``IO.SYS``              | 1996-08-24 | MS-DOS system kernel.                                     |
+-------------------------+------------+-----------------------------------------------------------+
| ``MSDOS.SYS``           | 1996-08-24 | Minimal stub (9 bytes) for Windows 95 compatibility.      |
+-------------------------+------------+-----------------------------------------------------------+
| ``QR.EXE``              | 1997-05-17 | QuickRestore main program; language selection, serial     |
|                         |            | entry, model matching, launches QROVL. PKLITE compressed. |
+-------------------------+------------+-----------------------------------------------------------+
| ``QR308A1C.DMI``        | 1997-05-30 | DMI/data placeholder file (0 bytes).                      |
+-------------------------+------------+-----------------------------------------------------------+
| ``QROVL.EXE``           | 1997-05-17 | QuickRestore overlay; interprets SCP script,              |
|                         |            | partitions/formats disk, runs PKUNZIP for ZIP restores.   |
+-------------------------+------------+-----------------------------------------------------------+
| ``UIABOMWR.EXE``        | 1997-05-17 | Factory tool; writes BOM ID to Compaq UIA on hidden disk  |
|                         |            | sectors. DIET compressed.                                 |
+-------------------------+------------+-----------------------------------------------------------+
| **CPQDOS/**             |            |                                                           |
+-------------------------+------------+-----------------------------------------------------------+
| ``CPQDOS/CPQDR.SYS``    | 1995-11-14 | Compaq device driver.                                     |
+-------------------------+------------+-----------------------------------------------------------+
| ``CPQDOS/CPQIDECD.SYS`` | 1997-05-30 | Compaq IDE CD-ROM driver (``/D:IDECD001``).               |
+-------------------------+------------+-----------------------------------------------------------+
| ``CPQDOS/DOSNMI.SYS``   | 1997-02-14 | DOS NMI (Non-Maskable Interrupt) handler; optional in     |
|                         |            | CONFIG.                                                   |
+-------------------------+------------+-----------------------------------------------------------+
| ``CPQDOS/EMM386.EXE``   | 1996-08-24 | Microsoft EMM386 expanded memory manager.                 |
+-------------------------+------------+-----------------------------------------------------------+
| ``CPQDOS/HIMEM.SYS``    | 1996-08-24 | Microsoft HIMEM extended memory manager.                  |
+-------------------------+------------+-----------------------------------------------------------+
| ``CPQDOS/MCDDRV.SYS``   | 1995-02-20 | CD-ROM driver.                                            |
+-------------------------+------------+-----------------------------------------------------------+
| ``CPQDOS/MSCDEX.EXE``   | 1996-08-24 | Microsoft CD-ROM Extensions (MSCDEX).                     |
+-------------------------+------------+-----------------------------------------------------------+
| ``CPQDOS/WCD235.SYS``   | 1996-08-30 | CD-ROM driver.                                            |
+-------------------------+------------+-----------------------------------------------------------+
| **TOOLS/**              |            |                                                           |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/ANSI.COM``      | 1992-07-01 | ANSI display driver (load/unload used by CPQR).           |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/ATTR.COM``      | 1990-05-08 | File attribute utility.                                   |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/CHKDSK.EXE``    | 1996-08-24 | MS-DOS disk check.                                        |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/CPQR.BAT``      | 1997-05-30 | Main restore entry; runs CPQZ (Compaq check), then        |
|                         |            | MSCDEX, SMARTDRV, QR.EXE.                                 |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/CPQS.BAT``      | 1997-05-30 | Alternate Compaq/restore batch script.                    |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/CPQX.EXE``      | 1997-05-29 | Displays “not a Compaq” message in multiple languages     |
|                         |            | when check fails. Packed.                                 |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/CPQY.COM``      | 1997-04-30 | Small COM stub; DEBUG patches it to show BIOS ID bytes.   |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/CPQZ.EXE``      | 1997-05-16 | Compaq identification check (INT 15h/!SIT and SMBIOS).    |
|                         |            | PKLITE packed.                                            |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/CPQZ.SCR``      | 1997-04-30 | DEBUG script; copies BIOS ID from ROM into CPQY for       |
|                         |            | display.                                                  |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/CRC.EXE``       | 1994-11-17 | CRC checksum utility.                                     |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/CR.TXT``        | 1997-05-12 | Small text/cfg file.                                      |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/CRY.TXT``       | 1997-05-12 | Small text/cfg file.                                      |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DEBUG.EXE``     | 1996-08-24 | MS-DOS Debug.                                             |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DNA.COM``       | 1992-03-01 | DataNet Systems ANSI display utility. Interprets commands |
|                         |            | like ``RESET``, ``GREEN ON GREEN``, ``CLEAR`` and emits   |
|                         |            | ANSI escape sequences (e.g. ``ESC[1;37H``, ``;44m``).     |
|                         |            | Supports BEEP, BLACK, BLUE, BRIGHT, CLEAR, CYAN, MAGENTA, |
|                         |            | NORM, YELLOW. Used in CPQR.BAT as                         |
|                         |            | ``DNA RESET GREEN ON GREEN CLEAR`` when Compaq check      |
|                         |            | fails. BAT2EXEC-compiled.                                 |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DNB.EXE``       | 1992-03-01 | DataNet Systems display utility. Displays text at a given |
|                         |            | ROW/COL with attributes (e.g. REVERSE, BLACK). Uses       |
|                         |            | Minnow Bear Computers (1985) runtime. Syntax implies      |
|                         |            | optional row/column and text; used for on-screen          |
|                         |            | diagnostics.                                              |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DND.EXE``       | 1992-03-01 | DataNet Systems utility. Related to DNB; references ASCII |
|                         |            | listing, DUMP, and output device. Used for                |
|                         |            | character/ASCII dump or formatted listing to screen or    |
|                         |            | device.                                                   |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DNK.COM``       | 1991-09-15 | Tiny (38-byte) keyboard utility. Waits for a key (INT     |
|                         |            | 16h); exits with that key's ASCII code as exit code (or   |
|                         |            | 0xFF for ESC). Used in batch files for ``ERRORLEVEL`` key |
|                         |            | checks (e.g. digit 1–9 or A–Z).                           |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DNL.EXE``       | 1996-02-15 | DataNet Systems ASCII formatted file-list/print utility   |
|                         |            | (1989). Lists or prints files with options: ``/7`` strip  |
|                         |            | high bit and line-drawing codes, ``/Cn`` compression      |
|                         |            | column, ``/D`` set defaults, ``/E`` 12 cpi, ``/H`` HP vs  |
|                         |            | Epson codes, ``/Ln`` lines per page, ``/Mn`` left margin, |
|                         |            | ``/N`` line numbers, ``/ODev`` output device or file,     |
|                         |            | ``/Sn`` lines per page, ``/Tn`` tab width, ``/Wn`` line   |
|                         |            | width. Output to LPT1 or file.                            |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DNN.COM``       | 1997-05-30 | DataNet Systems (1990–97) batch/script helper.            |
|                         |            | BAT2EXEC-compiled; references DNK, ``KEY``, ``ERRLVL``,   |
|                         |            | ``AND/OR``, ``EXIT``, and environment. Used for           |
|                         |            | conditional or key-driven batch logic.                    |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DNQ.EXE``       | 1991-12-18 | DataNet Systems V1.1 utility. Prompt/text and             |
|                         |            | environment-name related ("Prompt-Text", "EnvName"). Sets |
|                         |            | or queries environment or prompt strings for use in batch |
|                         |            | scripts.                                                  |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DNS.EXE``       | 1991-12-18 | DataNet Systems sort/record utility (DNS-Z 4.52, 15/91).  |
|                         |            | Used in CPQS.BAT as ``DNS file file 130 1-100`` (in-place |
|                         |            | sort or format of fixed-length records; 130 = record      |
|                         |            | length, 1-100 = record range). Borland C++; references    |
|                         |            | SORT, record length, disk I/O.                            |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DNU.EXE``       | 1991-12-30 | DataNet Systems hex/binary viewer–editor (internally      |
|                         |            | labeled "DNZ"). View/Save, navigation                     |
|                         |            | (Home/Up/Down/Left/Right/End), mnemonics,                 |
|                         |            | script/commands. Handles "Read Only" and edit; shows      |
|                         |            | runtime errors (overflow, stack, index, nil pointer).     |
|                         |            | Used for inspecting or patching binary files.             |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DNV.EXE``       | 1994-08-27 | Small (678-byte) cursor utility. Parses two numeric       |
|                         |            | arguments from the command line and calls INT 10h AH=02   |
|                         |            | (set cursor position). Sets BIOS cursor to row/column for |
|                         |            | display scripts.                                          |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/DNY.COM``       | 1997-05-29 | DataNet Systems (1990–97) display/demo utility. ANSI      |
|                         |            | attributes ("BRIGHT WHITE ON GREEN", "CLEAR"),            |
|                         |            | Display/Message, ASCII Dump, DOS environment, ESC key,    |
|                         |            | Video/Column. BAT2EXEC-compiled; used for on-screen       |
|                         |            | messages and simple ASCII dump in batch or diagnostic     |
|                         |            | flows.                                                    |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/EDIT.COM``      | 1996-08-24 | MS-DOS Editor.                                            |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/FDISK.EXE``     | 1996-08-24 | MS-DOS FDISK partitioning.                                |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/FORMAT.COM``    | 1996-08-24 | MS-DOS FORMAT.                                            |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/KILLDOSP.TXT``  | 1996-08-25 | Partition/script notes.                                   |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/LABEL.EXE``     | 1996-08-24 | Volume label utility.                                     |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/MAKEDOSP.TXT``  | 1996-08-22 | Instructions for creating DOS partition.                  |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/MAKEEXTP.TXT``  | 1996-08-22 | Instructions for extended partition.                      |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/makeft32.TXT``  | 1996-11-01 | Instructions for FAT32.                                   |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/MEM.EXE``       | 1996-08-24 | Memory usage display.                                     |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/MOVE.EXE``      | 1996-08-24 | Move/rename utility.                                      |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/OEMDMI.EXE``    | 1997-05-29 | DMI/SMBIOS viewer (``/DS``, ``/DB``); used after failed   |
|                         |            | Compaq check. Packed.                                     |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/PARTABLE.EXE``  | 1997-05-19 | Partition table utility.                                  |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/PHD1_1.EXE``    | 1997-05-19 | Compaq disk/preparation tool.                             |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/PHDISK.EXE``    | 1997-05-19 | Compaq disk preparation (e.g. hibernation).               |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/PHDISKF.EXE``   | 1997-05-20 | Compaq disk utility; resizes hibernation file to match    |
|                         |            | RAM.                                                      |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/PKUNZIP.EXE``   | 1993-02-01 | PKWARE unzip; used by QROVL to extract password-protected |
|                         |            | ZIPs.                                                     |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/QR2GBDSK.BAT``  | 1996-05-31 | Batch for 2 GB disk scenario.                             |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/SCANDISK.EXE``  | 1996-08-24 | MS-DOS ScanDisk.                                          |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/SDIR.EXE``      | 1997-05-20 | Directory listing utility.                                |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/SMARTDRV.EXE``  | 1996-08-24 | Microsoft disk cache; loaded by CPQR with                 |
|                         |            | ``/X B- C- D-``.                                          |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/SYS.COM``       | 1996-08-24 | System transfer (make drive bootable).                    |
+-------------------------+------------+-----------------------------------------------------------+
| ``TOOLS/X400.TXT``      | 1997-04-24 | Hibernation README for Presario 400 series (PHDISKF,      |
|                         |            | RAM/hibernation file).                                    |
+-------------------------+------------+-----------------------------------------------------------+
