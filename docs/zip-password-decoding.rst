=====================
ZIP password decoding
=====================


The Compaq Presario 4800 Quick Restore CD ships its Windows 95 installation as password-protected
ZIP files (``WIN95A.ZIP``, ``WIN95B.ZIP``, ``CPQDRV.ZIP``). The overlay executable ``QROVL.EXE``,
loaded by the main ``QR.EXE`` QuickRestore utility, reads a ``.SCP`` script file that describes
which files to restore and how. ZIP entries carry an encoded password that QROVL decodes at runtime
before invoking ``PKUNZIP.EXE``.

SCP Script File Format
======================

The ``.SCP`` file (e.g. ``MAP/80108.SCP``) is a plain-text script that drives the entire restore
process. The format is:

::

   <image_sectors>
   <cluster_sectors>
   <method> <args...>
   <method> <args...>
   ...

==== =================== ========================================
Line Field               Meaning
==== =================== ========================================
1    ``image_sectors``   Partition image size in 512-byte sectors
2    ``cluster_sectors`` FAT cluster size in sectors
3+   Method entries      One restore action per line
==== =================== ========================================

Each method entry begins with an integer method number. The remaining fields depend on the method:

====== ======================================= ====================================================
Method Format                                  Action
====== ======================================= ====================================================
4      ``4 <path> <flags>``                    Copy directory with attribute flags (``H`` = hidden)
11     ``11 <source.zip> <dest> <encoded_pw>`` Extract ZIP with encoded password
20     ``20 <command>``                        Execute a DOS command verbatim
====== ======================================= ====================================================

The ``80108.SCP`` for this CD:

::

   4935
   32
   11 \DATA\WIN95A.ZIP C:\ HQFNVPML@EHETJL
   11 \DATA\WIN95B.ZIP C:\ HQFNVPML@EHETJL
   11 \DATA\CPQDRV.ZIP C:\ HQFNVPML@EHETJL
   4 \SYSTEM.SAV H
   20 N:\PATCHES\QR-PATCH.BAT > NUL

Password Encoding Scheme
========================

The fourth field of method 11 entries is the encoded password. The encoding is a three-layer scheme:
a length prefix, a byte-level XOR, and a string reversal. Disassembly of QROVL.EXE reveals the exact
algorithm.

Decoding Algorithm
------------------

Given an encoded string ``E`` of length ``N``:

1. **Extract payload length.** ``length = E[0] & 0x1F``. The upper 3 bits of the first byte are
   unused; the lower 5 bits encode the number of payload bytes that follow (max 31).

2. **XOR the payload.** Each byte ``E[1]`` through ``E[length]`` is XOR'd with the constant
   ``0x03``.

3. **Reverse the result.** The XOR'd payload is copied in reverse order into the output buffer.

4. **Prepend the prefix.** The three bytes ``SMD`` (``0x53 0x4D 0x44``) are written to the front of
   the output buffer, before the reversed string. For method 11, the final password is
   ``"SMD" + reversed(xor(payload, 0x03))``.

   For methods other than 11 or 12, QROVL omits ``SMD`` and instead uses the hardcoded string
   ``PREDATOR`` as a prefix in the PKUNZIP command line, making the password
   ``"PREDATOR" + reversed(xor(payload, 0x03))``.

Relevant Disassembly
--------------------

The key code block in QROVL.EXE (at file offset ``0x3711``, within the RestoreFiles method-11 case):

.. code:: nasm

   ; --- Step 1-2: read payload, compute length ---
   mov  al, [0x149A]           ; first byte of encoded string
   cbw
   and  ax, 0x1F               ; length = byte & 0x1F
   mov  [bp-0xCC], ax          ; store length

   ; --- Step 3: XOR loop ---
   ; temp buffer at DS:0x1614 contains payload bytes E[1..length]
   .xor_loop:
       les  bx, [bp-0x24]      ; load pointer to current byte
       mov  al, [es:bx]        ; read byte
       cbw
       and  ax, 0xFF
       xor  ax, 0x03           ; XOR with 0x03
       les  bx, [bp-0x24]
       mov  [es:bx], al        ; write back
       add  word [bp-0x24], 1   ; advance pointer
       ; (loop continues until null terminator)

   ; --- Step 4: write "SMD" prefix ---
   mov  byte [0x149C], 0x44    ; buffer[2] = 'D'
   mov  byte [0x149B], 0x4D    ; buffer[1] = 'M'
   mov  byte [0x149A], 0x53    ; buffer[0] = 'S'

   ; --- Step 5: reverse copy ---
   ; For method 11: dest starts at buffer+3 (0x149D), after "SMD"
   ; Reads temp[length-1] down to temp[0], writes forward into dest
   .reverse_loop:
       cmp  word [bp-0xCC], 0   ; counter == 0?
       jz   .done
       mov  bx, [bp-0xCC]
       add  bx, -1              ; index = counter - 1
       mov  al, [bx+0x1614]    ; read temp[counter-1]
       les  bx, [bp-0x24]
       mov  [es:bx], al        ; write to dest
       sub  word [bp-0xCC], 1   ; counter--
       add  word [bp-0x24], 1   ; dest++
       jmp  .reverse_loop
   .done:
       mov  byte [es:bx], 0x00  ; null-terminate

Worked Example
--------------

Encoded string from SCP: ``HQFNVPML@EHETJL``

**Step 1 -- Length extraction:**

``'H'`` = ``0x48``. ``0x48 & 0x1F`` = **8**. The next 8 bytes are the payload.

**Step 2 -- XOR with 0x03:**

===== ======= ======== ======== =======
Index Encoded Hex      XOR 0x03 Decoded
===== ======= ======== ======== =======
1     ``Q``   ``0x51`` ``0x52`` ``R``
2     ``F``   ``0x46`` ``0x45`` ``E``
3     ``N``   ``0x4E`` ``0x4D`` ``M``
4     ``V``   ``0x56`` ``0x55`` ``U``
5     ``P``   ``0x50`` ``0x53`` ``S``
6     ``M``   ``0x4D`` ``0x4E`` ``N``
7     ``L``   ``0x4C`` ``0x4F`` ``O``
8     ``@``   ``0x40`` ``0x43`` ``C``
===== ======= ======== ======== =======

XOR result: ``REMUSNOC``

**Step 3 -- Reverse:**

``REMUSNOC`` → ``CONSUMER``

**Step 4 -- Prepend SMD:**

``SMD`` + ``CONSUMER`` = ``SMDCONSUMER``

The remaining 6 bytes of the encoded string (``EHETJL``) are ignored; the length field limits the
payload to 8 bytes.

PKUNZIP Command Construction
============================

After decoding the password, QROVL builds the PKUNZIP command line. The executable path is
hardcoded:

::

   A:\TOOLS\PKUNZIP.EXE

For method 11 entries, the password argument is constructed with a plain ``-s%s`` format (no
``PREDATOR`` prefix):

.. code:: nasm

   ; Method 11/12: password = decoded string as-is
   mov  ax, 0x149A              ; pointer to "SMDCONSUMER"
   ; ...
   ; sprintf(pw_buf, "-s%s", password)   ->   "-sSMDCONSUMER"

For other methods, the hardcoded ``PREDATOR`` prefix is used:

.. code:: nasm

   ; Other methods:
   ; sprintf(pw_buf, "-sPREDATOR%s", suffix)   ->   "-sPREDATOR..."

The full command is assembled from individual components via ``sprintf``:

::

     %s %s %s %s %s %s %s

With the arguments:

= ============================ ========================
# Value                        Example
= ============================ ========================
1 PKUNZIP path                 ``A:\TOOLS\PKUNZIP.EXE``
2 Attribute/extract flags      ``-Jhrs``
3 Overwrite flag               ``-o``
4 Directory flag               ``-d``
5 Password argument            ``-sSMDCONSUMER``
6 Source (CD drive + SCP path) ``N:\DATA\WIN95A.ZIP``
7 Destination                  ``C:\``
= ============================ ========================

Producing the final command:

::

   A:\TOOLS\PKUNZIP.EXE -Jhrs -o -d -sSMDCONSUMER N:\DATA\WIN95A.ZIP C:\

This is passed to ``system()`` (C runtime ``int system(const char *)``) for execution. A non-zero
return from PKUNZIP triggers the error message:

::

   **ERROR reported by PKUNZIP, returned value=%02Xh

C Equivalent
============

The following is a faithful C translation of the method-11 restore path in QROVL.EXE: parse the
``.SCP`` file, decode the password, build the PKUNZIP command line, and execute it. It targets the
latest 16-bit real-mode DOS compilers available when this ISO was produced (August 1997):

=============== ============ =====================
Compiler        Version      Build command
=============== ============ =====================
Borland C++     4.52 (1996)  ``bcc -ms restore.c``
Turbo C++       3.0 (1991)   ``tcc -ms restore.c``
Microsoft C/C++ 7.0 (1992)   ``cl /AS restore.c``
Visual C++      1.52c (1994) ``cl /AS restore.c``
Watcom C/C++    11.0 (1997)  ``wcl -ms restore.c``
Symantec C++    7.0 (1996)   ``sc -ms restore.c``
=============== ============ =====================

All six accept ``-ms`` or ``/AS`` for the small memory model.

.. code:: c

   /*
    * restore.c -- Parse Compaq QuickRestore .SCP files and invoke PKUNZIP.
    *
    * Faithful C translation of the method-11 (ZIP extraction) path in
    * QROVL.EXE from the Compaq Presario 4800 Quick Restore CD (1997).
    *
    * Usage:  restore <scp_file> <cd_drive_letter>
    *   e.g.  restore A:\MAP\80108.SCP N
    *
    * Compile (small model, 16-bit real mode DOS):
    *   Borland C++ 4.52   :  bcc -ms restore.c
    *   Turbo C++ 3.0      :  tcc -ms restore.c
    *   Microsoft C 7.0    :  cl /AS restore.c
    *   Visual C++ 1.52c   :  cl /AS restore.c
    *   Watcom C/C++ 11.0  :  wcl -ms restore.c
    *   Symantec C++ 7.0   :  sc -ms restore.c
    */

   #include <stdio.h>
   #include <stdlib.h>
   #include <string.h>

   #define XOR_KEY      0x03
   #define LENGTH_MASK  0x1F

   #define PKUNZIP_PATH "A:\\TOOLS\\PKUNZIP.EXE"
   #define PKUNZIP_ARGS "-Jhrs -o -d"

   /*
    * Decode a password field from an SCP method-11 entry.
    *
    * The encoding (from QROVL.EXE disassembly):
    *   1. encoded[0] & 0x1F = payload length
    *   2. encoded[1..length] each XOR'd with 0x03
    *   3. XOR'd result reversed
    *   4. "SMD" prepended (method 11) or result used as PREDATOR suffix
    *
    * out[] must hold at least 3 + length + 1 bytes.
    */
   static void decode_password(const char *encoded, int method, char *out)
   {
       int length;
       char temp[32];
       int i;

       length = encoded[0] & LENGTH_MASK;

       /* XOR each payload byte with 0x03. */
       for (i = 0; i < length; i++)
           temp[i] = (char)(encoded[1 + i] ^ XOR_KEY);
       temp[length] = '\0';

       if (method == 11 || method == 12) {
           /*
            * Method 11/12: prepend "SMD", then write the XOR'd payload
            * in reverse.  The original sets these bytes individually:
            *   mov byte [0x149A], 0x53   ; 'S'
            *   mov byte [0x149B], 0x4D   ; 'M'
            *   mov byte [0x149C], 0x44   ; 'D'
            */
           out[0] = 'S';
           out[1] = 'M';
           out[2] = 'D';
           for (i = 0; i < length; i++)
               out[3 + i] = temp[length - 1 - i];
           out[3 + length] = '\0';
       } else {
           /*
            * Other methods: reverse without "SMD".  QROVL prepends
            * "PREDATOR" via the format string "-sPREDATOR%s".
            */
           for (i = 0; i < length; i++)
               out[i] = temp[length - 1 - i];
           out[length] = '\0';
       }
   }

   /*
    * Parse one SCP line into its fields.
    * Returns the method number, or 0 on blank/unparseable lines.
    */
   static int parse_scp_line(const char *line,
                             int *method,
                             char *source,
                             char *dest,
                             char *encoded_pw)
   {
       source[0] = dest[0] = encoded_pw[0] = '\0';
       if (sscanf(line, "%d", method) != 1)
           return 0;
       if (*method == 11 || *method == 12) {
           if (sscanf(line, "%*d %127s %127s %63s",
                      source, dest, encoded_pw) < 3)
               return 0;
       }
       return *method;
   }

   int main(int argc, char *argv[])
   {
       FILE *fp;
       char line[256];
       char cmd[256];
       char source[128], dest[128], encoded_pw[64];
       char password[64];
       int image_sectors, cluster_sectors;
       int method;
       int cd_drive;
       int dest_drive;
       int rc;

       if (argc < 3) {
           fprintf(stderr, "Usage: %s <scp_file> <cd_drive_letter>\n",
                   argv[0]);
           return 1;
       }

       cd_drive = argv[2][0];

       fp = fopen(argv[1], "r");
       if (fp == NULL) {
           fprintf(stderr, "Cannot open %s\n", argv[1]);
           return 1;
       }

       /* Header: image size in sectors, cluster size in sectors. */
       if (fgets(line, sizeof(line), fp) == NULL) goto bad_scp;
       image_sectors = atoi(line);
       if (fgets(line, sizeof(line), fp) == NULL) goto bad_scp;
       cluster_sectors = atoi(line);
       (void)image_sectors;
       (void)cluster_sectors;

       /* Process each method entry. */
       while (fgets(line, sizeof(line), fp) != NULL) {
           if (!parse_scp_line(line, &method, source, dest, encoded_pw))
               continue;

           if (method != 11 && method != 12)
               continue;

           decode_password(encoded_pw, method, password);
           dest_drive = dest[0];

           /*
            * Build the PKUNZIP command.  QROVL uses:
            *   sprintf(cmd, "  %s %s %s %s %s %s %s",
            *           pkunzip, "-Jhrs", "-o", "-d",
            *           pw_arg, src_path, dst_path);
            */
           sprintf(cmd, "%s %s -s%s %c:%s %c:\\",
                   PKUNZIP_PATH, PKUNZIP_ARGS,
                   password, cd_drive, source, dest_drive);

           printf("Unzipping files ...\n");
           rc = system(cmd);
           if (rc != 0) {
               fprintf(stderr,
                       "**ERROR reported by PKUNZIP, returned value=%02Xh\n",
                       rc);
               fclose(fp);
               return 1;
           }
       }

       fclose(fp);
       return 0;

   bad_scp:
       fprintf(stderr, "**ERROR: bad SCP file format\n");
       fclose(fp);
       return 1;
   }

Summary
=======

The ZIP password for this recovery CD is ``SMDCONSUMER``. It is encoded in the ``.SCP`` script
file as ``HQFNVPML@EHETJL`` using a simple three-step scheme: payload length in the first byte's low
5 bits, XOR with ``0x03``, and string reversal, with the fixed prefix ``SMD`` prepended for
method-11 (ZIP) entries. The encoding is not cryptographic -- it merely prevents the password from
appearing as a readable string in the script file or in a casual ``strings`` dump of the binary.
