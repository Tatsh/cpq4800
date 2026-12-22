==============================
Computer identification checks
==============================


The `Compaq Presario 4800 Quick Restore CD <https://archive.org/details/wan-05921-q-8>`__ verifies
the machine is a genuine Compaq before allowing installation. The orchestration is in
``TOOLS/CPQR.BAT``, and the primary check binary is ``CPQZ.EXE``.

.. _overall-flow-cpqrbat:

Overall Flow (``CPQR.BAT``)
===========================

1. ``CPQZ.EXE`` runs. Errorlevel 0 = Compaq confirmed, skip to ``:AOK``. Errorlevel >= 1 = not a
   Compaq.
2. On failure, it enters the ``:CPQ`` diagnostic path: displays BIOS ID bytes, shows DMI info, and
   runs ``CPQX.EXE`` to display a multilingual error message blocking installation.

.. code:: batch

   :TST
   \TOOLS\CPQZ.EXE
   IF NOT ERRORLEVEL 1 GOTO AOK

   :CPQ
   \TOOLS\ANSI.COM > NUL
   \TOOLS\DNA RESET GREEN ON GREEN CLEAR
   DIR \TOOLS
   \TOOLS\ANSI.COM /U > NUL
   \TOOLS\DEBUG \TOOLS\CPQY.COM < \TOOLS\CPQZ.SCR
   \TOOLS\OEMDMI /DS
   \TOOLS\OEMDMI /DB
   \TOOLS\CPQX.EXE
   IF ERRORLEVEL 1 GOTO XIT

   :AOK
   SET FIXP=N:
   SET PATH=A:\;A:\TOOLS;A:\CPQDOS
   LH \CPQDOS\MSCDEX.EXE /D:IDECD001 /L:N
   LH \TOOLS\SMARTDRV /X B- C- D-
   LH \QR.EXE %1 %2 %3 %4 %5

   :XIT

.. _cpqzexe----the-primary-check-two-tier:

``CPQZ.EXE`` -- The Primary Check (two-tier)
============================================

Disassembly of the unpacked ``CPQZU.EXE`` reveals a two-tier verification.

Tier 1: Compaq-proprietary INT 15h (AX=E807h)
---------------------------------------------

.. code:: nasm

   MOV AX, 0xE807       ; Compaq-specific BIOS function
   INT 0x15             ; call BIOS
   JC  tier2            ; if unsupported, try tier 2
   MOV EAX, 0x54495321  ; signature "!SIT" (System Information Table)
   CMP [ES:BX], EAX     ; check returned pointer
   JNZ tier2            ; no match -> try tier 2
   JMP exit_success     ; match -> this IS a Compaq

This is a Compaq-proprietary BIOS extension. If the BIOS supports it and returns a pointer to a
structure beginning with the ``!SIT`` signature, the computer is immediately confirmed as a Compaq
(exit code 0).

.. _tier-2-pnp-bios--smbios-manufacturer-string-check:

Tier 2: PnP BIOS + SMBIOS Manufacturer String Check
---------------------------------------------------

If Tier 1 fails (non-Compaq BIOS or older Compaq BIOS), it falls back to the industry-standard PnP
BIOS path:

1. **Scan ROM for** ``$PnP``: Scans the entire 64KB ROM BIOS segment (``F000:0000``-``F000:FFFF``)
   for the Plug and Play signature ``$PnP`` (dword ``0x506E5024``).

2. **Extract PnP entry point**: Reads the real-mode entry point (offset+segment) and data segment
   from the PnP Installation Check Structure at offsets +0x0D, +0x0F, and +0x1B.

3. **PnP Function 50h -- Get SMBIOS Information**: Calls the PnP BIOS with function ``0x50`` to
   retrieve SMBIOS table metadata (number of structures, storage base address, etc.).

4. **PnP Function 51h -- Iterate SMBIOS Structures**: Loops through SMBIOS structures searching for
   Type 1 (System Information). It checks each structure's type byte and handles the end-of-table
   marker (``0xFFFF``).

5. **String comparison against "Compaq"**: When Type 1 is found, it reads the string table (at
   offset +8 past the formatted header) and performs a byte-exact comparison:

.. code:: nasm

   LODSD               ; load 4 bytes
   CMP EAX, 0x706D6F43 ; "Comp"
   JNZ fail
   LODSW               ; load 2 bytes
   CMP AX, 0x7161      ; "aq"
   JNZ fail
   LODSB               ; load 1 byte
   CMP AL, 0x0         ; null terminator
   JNZ fail

The manufacturer string in the SMBIOS Type 1 structure must be exactly ``"Compaq\0"``. Any other
manufacturer name causes exit code 1 (failure).

6. **Parse product model ID**: After confirming "Compaq", it parses the next 4 bytes as ASCII hex
   digits into a 16-bit product identifier (returned in AX), using a standard hex-to-nibble
   conversion that handles both ``0-9`` and ``A-F``.

.. _cpqycom--cpqzscr----bios-id-diagnostic:

``CPQY.COM`` + ``CPQZ.SCR`` -- BIOS ID Diagnostic
=================================================

When the check fails, DEBUG patches and runs ``CPQY.COM`` to display what's at the BIOS
identification area:

- ``CPQZ.SCR`` (a DEBUG script): ``M F000:FFEA L 6 0108`` copies 6 bytes from ROM address
  ``F000:FFEA`` into offset ``0x108`` of ``CPQY.COM``, overwriting the placeholder string
  ``CPQTST``.
- ``CPQY.COM`` (17 bytes): Calls DOS INT 21h/AH=09h to print the string at offset 0x108 to the
  console. On a real Compaq, ``F000:FFEA`` would contain ``COMPAQ``; on other machines, whatever is
  there gets displayed for diagnostic purposes.

.. _oemdmiexe----dmi-display:

``OEMDMI.EXE`` -- DMI Display
=============================

Run with ``/DS`` (system info) and ``/DB`` (BIOS info), this utility reads SMBIOS tables via PnP
BIOS and displays manufacturer, product name, version, serial number, and BIOS details -- providing
the technician with diagnostic info about why the check failed.

.. _cpqxexe----multilingual-error-display:

``CPQX.EXE`` -- Multilingual Error Display
==========================================

A custom scripting interpreter that displays the blocking error in 10+ languages:

+------------------+-------------------------------------------------------------------------------+
| Language         | Message                                                                       |
+==================+===============================================================================+
| English          | "This is not a COMPAQ PC" / "COMPAQ QUICK RESTORE CD IS DESIGNED FOR COMPAQ   |
|                  | COMPUTERS"                                                                    |
+------------------+-------------------------------------------------------------------------------+
| Finnish          | "ei ole Compaq-tuote"                                                         |
+------------------+-------------------------------------------------------------------------------+
| Dutch            | "Dit is geen Compaq computer"                                                 |
+------------------+-------------------------------------------------------------------------------+
| German           | "Dies ist kein Compaq Computer"                                               |
+------------------+-------------------------------------------------------------------------------+
| Swedish          | "Detta är inte en Compaq-produkt"                                             |
+------------------+-------------------------------------------------------------------------------+
| Portuguese       | "Este não é um computador Compaq"                                             |
+------------------+-------------------------------------------------------------------------------+
| French           | "Ceci n'est pas une machine Compaq"                                           |
+------------------+-------------------------------------------------------------------------------+
| Spanish          | "Esto no es una computadora Compaq"                                           |
+------------------+-------------------------------------------------------------------------------+
| Norwegian/Danish | "Dette er ikke et produkt fra Compaq"                                         |
+------------------+-------------------------------------------------------------------------------+

It returns errorlevel 1 to block the installation.

Bypass Patch
============

The simplest bypass is a batch file edit. A binary patch on the unpacked EXE is also possible.

Option 1: Batch File Edit (simplest)
------------------------------------

In ``TOOLS/CPQR.BAT``, comment out the check on line 5:

.. code:: diff

   -\TOOLS\CPQZ.EXE
   +REM \TOOLS\CPQZ.EXE

Since ``ERRORLEVEL`` will not be set, ``IF NOT ERRORLEVEL 1 GOTO AOK`` will always branch to
``:AOK``, skipping the entire diagnostic/blocking path.

.. _option-2-binary-patch-on-cpqzuexe:

Option 2: Binary Patch on ``CPQZU.EXE``
---------------------------------------

The entry point of the unpacked executable is:

.. code:: text

   0x00: B8 07 E8    MOV AX, 0xE807   ; begin Compaq check
   ...
   0x1F: B8 00 4C    MOV AX, 0x4C00   ; exit code 0 (success)
   0x22: CD 21       INT 0x21

At code offset ``0x00`` (file offset ``0x200``), replace the first 3 bytes:

========= ============ ============ =============================
Offset    Original     Patched      Meaning
========= ============ ============ =============================
``0x200`` ``B8 07 E8`` ``EB 1D 90`` ``JMP SHORT +0x1D`` / ``NOP``
========= ============ ============ =============================

This unconditionally jumps to the "exit with code 0" path at ``0x1F``, bypassing both tiers of the
check.

Since the shipped ``CPQZ.EXE`` is PKLITE-compressed, rename the patched ``CPQZU.EXE`` to
``CPQZ.EXE`` to use it.

C Equivalent
============

The following is a faithful C translation of the entire ``CPQZ.EXE`` check logic. It targets the
latest 16-bit real-mode DOS compilers available when this ISO was produced (May 1997):

=============== ============ ==================
Compiler        Version      Build command
=============== ============ ==================
Borland C++     4.52 (1996)  ``bcc -ms cpqz.c``
Turbo C++       3.0 (1991)   ``tcc -ms cpqz.c``
Microsoft C/C++ 7.0 (1992)   ``cl /AS cpqz.c``
Visual C++      1.52c (1994) ``cl /AS cpqz.c``
Watcom C/C++    11.0 (1997)  ``wcl -ms cpqz.c``
Symantec C++    7.0 (1996)   ``sc -ms cpqz.c``
=============== ============ ==================

All six accept ``-ms`` or ``/AS`` for the small memory model (``CS == DS == SS``). Symantec C++ 7.0
is the last release in the Zortech/Symantec/Digital Mars lineage to include a 16-bit DOS real-mode
compiler.

.. code:: c

   /*
    * cpqz.c -- Compaq computer identification check.
    *
    * Faithful C translation of CPQZ.EXE from the Compaq Presario 4800
    * Quick Restore CD (1997).
    *
    * Returns errorlevel 0 if the SMBIOS Type 1 manufacturer is "Compaq",
    * errorlevel 1 otherwise.
    *
    * Compile (small model, 16-bit real mode DOS):
    *   Borland C++ 4.52   :  bcc -ms cpqz.c
    *   Turbo C++ 3.0      :  tcc -ms cpqz.c
    *   Microsoft C 7.0    :  cl /AS cpqz.c
    *   Visual C++ 1.52c   :  cl /AS cpqz.c
    *   Watcom C/C++ 11.0  :  wcl -ms cpqz.c
    *   Symantec C++ 7.0   :  sc -ms cpqz.c
    */

   #include <dos.h>
   #ifdef __WATCOMC__
   #include <i86.h>
   #endif

   #define SIT_SIG  0x54495321UL /* "!SIT" */
   #define PNP_SIG  0x506E5024UL /* "$PnP" */

   #define PNP_GET_SMBIOS_INFO   0x50
   #define PNP_GET_SMBIOS_STRUCT 0x51

   /* PnP BIOS real-mode entry: far call, C calling convention. */
   typedef int (far cdecl *PNP_ENTRY)();

   /*
    * Tier 1 -- Compaq-proprietary INT 15h AX=E807h.
    * On Compaq BIOSes this returns ES:BX pointing to a System Information
    * Table whose first dword is the signature "!SIT" (0x54495321).
    */
   static int check_sit(void)
   {
       union REGS r;
       struct SREGS sr;
       unsigned long far *p;

       r.x.ax = 0xE807;
       int86x(0x15, &r, &r, &sr);
       if (r.x.cflag)
           return 0;
       p = (unsigned long far *)MK_FP(sr.es, r.x.bx);
       return *p == SIT_SIG;
   }

   /*
    * Scan F000:0000..F000:FFFF for the PnP BIOS "$PnP" signature.
    */
   static unsigned char far *find_pnp(void)
   {
       unsigned long far *p;
       unsigned i;

       for (i = 0; i < 0x4000u; i++) {
           p = (unsigned long far *)MK_FP(0xF000, i * 4);
           if (*p == PNP_SIG)
               return (unsigned char far *)p;
       }
       return (unsigned char far *)0;
   }

   /*
    * Convert one ASCII hex character ('0'-'9', 'A'-'F') to 0-15.
    * Matches the original nibble conversion exactly: mask low 4 bits
    * of the character, then add 9 if the original was >= 0x40.
    */
   static unsigned char hex_nibble(unsigned char c)
   {
       unsigned char v = c & 0x0F;
       if (c >= 0x40)
           v += 9;
       return v;
   }

   /*
    * Tier 2 -- PnP BIOS / SMBIOS manufacturer string check.
    *
    * Locates the PnP BIOS entry point, calls function 50h to obtain the
    * SMBIOS table base address, then iterates structures with function 51h
    * until it finds Type 1 (System Information).  The first string in the
    * Type 1 string table must be exactly "Compaq\0".
    *
    * On success *model_id receives the 4-digit hex product identifier
    * that follows the manufacturer string.
    */
   static int check_smbios(unsigned int *model_id)
   {
       unsigned char far *pnp;
       PNP_ENTRY entry;
       unsigned int entry_off, entry_seg, data_seg;
       unsigned char dmi_rev;
       unsigned int num_structs, struct_size, dmi_stor_size;
       unsigned long dmi_stor_base;
       unsigned int dmi_seg, handle;
       unsigned char buf[256];
       unsigned char *str;
       int rc;
       unsigned int i;

       pnp = find_pnp();
       if (!pnp)
           return 1;

       entry_off = *(unsigned int far *)(pnp + 0x0D);
       entry_seg = *(unsigned int far *)(pnp + 0x0F);
       data_seg  = *(unsigned int far *)(pnp + 0x1B);
       entry = (PNP_ENTRY)MK_FP(entry_seg, entry_off);

       rc = entry(PNP_GET_SMBIOS_INFO,
                  (unsigned char far *)&dmi_rev,
                  (unsigned int far *)&num_structs,
                  (unsigned int far *)&struct_size,
                  (unsigned long far *)&dmi_stor_base,
                  (unsigned int far *)&dmi_stor_size,
                  data_seg);
       if (rc != 0)
           return 1;

       dmi_seg = (unsigned int)(dmi_stor_base >> 4);

       for (i = 0; ; i++) {
           handle = i;
           rc = entry(PNP_GET_SMBIOS_STRUCT,
                      (unsigned int far *)&handle,
                      (unsigned char far *)buf,
                      dmi_seg,
                      data_seg);
           if (rc != 0)
               return 1;
           /* Handle 0xFFFF marks the end of the SMBIOS table. */
           if (*(unsigned int *)(buf + 2) == 0xFFFFu)
               return 1;
           /* Type 1 = System Information. */
           if (buf[0] == 0x01)
               break;
       }

       /*
        * The Type 1 formatted area is 8 bytes in SMBIOS v2.0:
        *   +0  Type       (byte)  = 0x01
        *   +1  Length     (byte)  = 0x08
        *   +2  Handle     (word)
        *   +4  Manufacturer  (string index)
        *   +5  Product Name  (string index)
        *   +6  Version       (string index)
        *   +7  Serial Number (string index)
        *
        * The string table immediately follows the formatted area.
        * String index 1 is the first null-terminated string, which
        * is assumed to be the Manufacturer.
        */
       str = buf + 8;

       if (*(unsigned long *)str != 0x706D6F43UL)  /* "Comp" */
           return 1;
       str += 4;
       if (*(unsigned int *)str != 0x7161u)        /* "aq" */
           return 1;
       str += 2;
       if (*str != '\0')
           return 1;
       str++;

       /* Parse the 4-digit hex product identifier that follows. */
       *model_id  = (unsigned int)hex_nibble(str[0]) << 12;
       *model_id |= (unsigned int)hex_nibble(str[1]) << 8;
       *model_id |= (unsigned int)hex_nibble(str[2]) << 4;
       *model_id |= (unsigned int)hex_nibble(str[3]);

       return 0;
   }

   int main(void)
   {
       unsigned int model_id;

       if (check_sit())
           return 0;
       if (check_smbios(&model_id) == 0)
           return 0;
       return 1;
   }

Summary
=======

The check is: **"Is the SMBIOS Type 1 System Information manufacturer string exactly ``Compaq``?"**
-- with a fast-path shortcut via Compaq's proprietary INT 15h/AX=E807h ``!SIT`` interface for Compaq
BIOSes that support it.
