# OBD2 scan notes for a repair visit

Ever get “0 codes” on one screen and “no response” on the next? This worksheet keeps both observations. Print it before a visit, use the spreadsheet with an existing scan, or copy the short example below into your own notes.

**[Print the worksheet (PDF)](https://github.com/MishaGolovatyi/obd2-scan-notes/releases/download/v1.0.0/scan-notes.pdf)** · **[Download the offline kit (ZIP)](https://github.com/MishaGolovatyi/obd2-scan-notes/releases/download/v1.0.0/rpm-cloud-scan-notes-v1.zip)** · [Fill out a report online](https://myrpmcloud.com/obd2-scan-report)

The kit includes the printable sheet, a form that runs in your browser without a connection, a [blank scan log](scan-log.csv) and a [fictional example](example.csv).

## What to keep

1. **The symptom.** When did it happen? Write down whether the engine was cold or warm, whether the car was stopped or moving and how the warning lamp behaved.
2. **The controller.** Copy the name your scanner shows. Use a separate sheet for each controller. Leave unknowns blank.
3. **All three lists.** Check stored, pending and permanent separately if available. Use the status labels below. Copy every character of a code, including the first letter and leading zeros.
4. **A freeze frame.** If available, keep its associated code and units. A freeze frame is a snapshot recorded when a fault was detected. A live reading you took later is a different observation.
5. **Changes since the first scan.** Note whether there was a repair, a battery disconnect or a memory reset. Keep the original scan and the follow-up separate.

Do this only when parked safely. If the check engine light keeps flashing, power drops or the car behaves abnormally, stop as soon as it’s safe and get help. Follow the vehicle manual. Never keep driving to record a symptom.

## Keep a negative result separate from a missing result

| List status | Use it when |
| --- | --- |
| Codes returned | The scanner showed one or more codes for this list. |
| Checked, none | This specific list returned a valid empty result. |
| No response | The request failed, timed out or did not return a usable result. |
| Unsupported | The tool or vehicle explicitly reports that this check is unavailable. |
| Not checked | You didn’t run it or cannot tell whether it ran. |

## Example handoff

> The idle felt uneven after warming up. The lamp stayed steady. The engine scan returned stored P0302, a checked empty pending list and no permanent list response. The freeze frame for P0302 showed 845 rpm, 0 mph and 190 °F. I have the original scan. Can you confirm the missing list and check what caused the cylinder 2 misfire?

This is a fictional example. The zero in the speed column is a real value within the example. An empty cell means no reading was recorded. A code by itself cannot tell you what part to buy.

## Using the files

- Download the PDF to print a one-page worksheet. For the offline form, extract the ZIP and open `scan-notes.html` in your browser. It works without a network connection or scripts. Check the print preview and save a private copy before closing the page.
- In the CSV, keep one row per snapshot. Keep codes as text and put multiple codes in the same field separated by a space. The speed, temperature and load columns specify units. Duplicate a row for another snapshot and give it a distinct local label.
- **Keep your completed files private.** Never post VINs, account details, home addresses, routes or raw vehicle logs in a public repository or issue. Review any copy you decide to share with a shop.

## Online tools and references

I built this alongside [RPM Cloud](https://myrpmcloud.com/), an Android OBD2 app in private preview. You can also [look up a common code](https://myrpmcloud.com/obd2-code-lookup). Both browser tools work with readings you already have and require no sign-in or upload.

For more on [permanent codes](https://www.bar.ca.gov/arsc/newsletters/newsletter/fall-2019/permanent-diagnostic-trouble-codes), [readiness monitors](https://www.bar.ca.gov/obd-test-reference) or [warning lights](https://info.oregon.aaa.com/the-check-engine-light-six-common-causes-and-what-to-do/), see the California Bureau of Automotive Repair and AAA. A qualified technician can confirm the cause and advise on repairs.
