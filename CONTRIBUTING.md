# Contributing

Contributions that improve the accuracy of the catalog are welcome. Please read
this page before opening an issue or pull request. Pull requests that breach
the rules below will be closed without review.

## What a good contribution contains

Every proposed change to a map or axis definition should include:

- the software build and the SHA-256 of the **decoded** image you worked from
  (never the image itself);
- the first-block file offset, dimensions, storage format and axis links;
- the conversion (factor and offset) and how it was derived;
- a reproducible code reference: the address of the lookup, the input
  register(s) and the consumer; or
- an anonymized measurement that confirms the interpretation.

See [validation and open research](docs/validation.md) for the kinds of
evidence that move an entry from **candidate** to **traced**.

## What must never be submitted

The repository holds documentation and metadata only. Do not commit, attach
or link to:

1. **Firmware or flash content.** No `.bin`, `.hex`, `.ori`, `.s19`, `.rom`
   or EEPROM dumps, in whole or in part. Hex excerpts in documentation must
   stay at operand level: a few bytes needed to identify one instruction or
   one axis header, never a listing. Do not paste disassembly blocks.
2. **Manufacturer documents.** No DAMOS, A2L, ASAP2, workshop manuals, engineering
   specifications or any other confidential or leaked material.
3. **Protection bypasses.** Nothing about immobilizer, security access,
   checksum correction, anti-tuning or seed-key routines.
4. **Emissions defeat.** Nothing that describes how to disable, mask or
   falsify catalyst, oxygen sensor, misfire, EVAP or any other
   emissions-related monitor or readiness state. Describing how a monitor
   works for diagnostic purposes is in scope; describing how to defeat it is
   not.
5. **Personal data.** No VINs, registration numbers, names, phone numbers,
   email addresses, locations or unredacted log files. Strip identifying
   metadata from measurement files before sharing derived numbers.
6. **Specific tuning values.** The catalog documents where data lives and
   what it means. It does not recommend values. Do not add "suggested" or
   "stage" settings.

The `.gitignore` blocks the common binary and log formats. That is a safety
net, not permission to work around it.

## Licensing of contributions

By submitting a contribution you agree that:

- everything you submit is licensed under [CC BY-NC-SA 4.0](LICENSE-DOCS);
- the contribution is your own work or material you have the right to
  submit under those terms, and it does not include confidential information
  belonging to a third party.

## Process

1. Open an issue first for anything larger than a one-line correction, so the
   evidence can be discussed before work is duplicated.
2. Treat [docs/catalog.md](docs/catalog.md) and [docs/axes.md](docs/axes.md)
   as the source of truth. A change to a definition goes there first, and the
   WinOLS map pack in `data/` is updated to match in the same pull request.
3. Describe in the pull request what evidence supports the change and which
   entries change status.

## Reporting problems with existing content

If you believe something already in the repository breaches the rules above,
or infringes your rights, open an issue. See [NOTICE](NOTICE) for what to
include. Reports are handled promptly.
