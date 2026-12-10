# Hotel Manifest CSV file documentation

## Overview

<figure><img src="../.gitbook/assets/23.09.2026_09.56.37_REC.png" alt=""><figcaption></figcaption></figure>

This file contains booking-related information that is sent to MTS Globe for hotel reporting purposes. In Tourpaq Office, the report is called **Hotel Manifest CSV**. The report includes:

* Passenger information
* Booking references
* Travel dates
* Product information
* Notes and operational details

The file format is CSV (Comma-Separated Values) and is designed to support automated processing by external supplier systems.

***

## Purpose

The purpose of this file is to:

* Share booking information with MTS Globe
* Report hotel reservations and related services
* Provide passenger and operational travel details
* Support supplier handling and operational workflows
* Synchronize booking information between Tourpaq and MTS Globe

***

## File Content Overview

The file contains one row for each hotel room in a booking. A booking with more than one room has one row per room, and the **Reference** ends with the room number, for example `12345678-2`.

***

## Header

All three files (new, canx, and amend) have the same header. It has 35 columns, in this order:

```
Office;Distributor;Brand;Reference;Pax Name;ADT;Additional Adults;Adult_Ages;CHD;CHD Ages;Child Names;INF;Infant Names;Book Date;Start Date;End Date;P.Type;P.Code;Unit;Base;PickUpDropOff Hotel;DropOffInterTf;Flight Airline;Flight No;Flight DEP Airport;Flight ARR Airport;Flight DEP TIME;Flight ARR TIME;AGENT;Cost;Cost Currency;Price;Price Currency;Note;Quantity
```

Tourpaq has no data for some columns. Those columns are in every file, and their cells are empty.

***

## Column Documentation

| Column                                                               | Description                                                                                                                                                | Example                             | Purpose                                                                              |
| -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------ |
| Office                                                               | The **Handling Code** of the hotel's supplier. Empty when the supplier has no Handling Code                                                                | LPA                                 | Identifies the operational office                                                    |
| Distributor                                                          | The **Distributor Code** of the hotel's supplier. When the supplier has no Distributor Code: the first four letters of the supplier name, in capitals      | TPQ                                 | Identifies the booking distributor                                                   |
| Brand                                                                | Brand associated with the booking                                                                                                                          | Tourpaq DK                          | Used for brand segmentation                                                          |
| Reference                                                            | Booking number. For a booking with more than one room: the booking number and the room number                                                              | 13900 or 13900-2                    | Unique booking identifier                                                            |
| Pax Name                                                             | The first passenger in the room, as registered in the booking: last name, then first name. No capitals are added and no title (MR, MS)                     | Kolen, Rosa Johanna                 | Primary booking passenger                                                            |
| ADT                                                                  | Number of adults in the room. A child registered as the first passenger counts as an adult                                                                 | 2                                   | Total adult passengers                                                               |
| Additional Adults                                                    | Names of the other adults in the room, as registered, separated by `\|`                                                                                    | Kolen, Peter \| Kolen, Anna         | Additional travellers                                                                |
| Adult\_Ages                                                          | Always empty                                                                                                                                               |                                     | Part of the format; Tourpaq does not report adult ages                               |
| CHD                                                                  | Number of children in the room, not counting a child registered as the first passenger                                                                     | 2                                   | Total child passengers                                                               |
| CHD Ages                                                             | Age of each child in the reported room, comma-separated. Always present in the file; populated only when the room contains children, otherwise left blank. | 4,7                                 | Each child age is calculated on the check-out date of the actual hotel room reported |
| Child Names                                                          | Names of the children in the room, as registered, separated by `\|`. A child registered as the first passenger is not included                             | Kolen, Mia                          | Child passenger details                                                              |
| INF                                                                  | Number of infants in the room                                                                                                                              | 0                                   | Total infant passengers                                                              |
| Infant Names                                                         | Always empty. Infants are reported only in **INF**                                                                                                         |                                     | Part of the format                                                                   |
| Book Date                                                            | Booking creation date, in the format DD/MM/YYYY                                                                                                            | 23/09/2026                          | Date the booking was created                                                         |
| Start Date                                                           | Check-in date of the room, in the format DD/MM/YYYY                                                                                                        | 15/10/2026                          | Arrival or service start                                                             |
| End Date                                                             | Check-out date of the room, in the format DD/MM/YYYY                                                                                                       | 22/10/2026                          | Departure or service end                                                             |
| P.Type                                                               | Product type                                                                                                                                               | AC                                  | Identifies service category                                                          |
| P.Code                                                               | Product code                                                                                                                                               | Barcelona Hotel Used For Automation | Supplier product code                                                                |
| Unit                                                                 | Room or service unit                                                                                                                                       | Room 2-4 beds                       | Operational unit information                                                         |
| Base                                                                 | Board basis or service basis                                                                                                                               | HB                                  | Accommodation basis                                                                  |
| Note                                                                 | Operational booking note                                                                                                                                   | Non-smoking room please             | Supplier or operational comments                                                     |
| **PickUpDropOff Hotel** through **Price Currency**, and **Quantity** | Always empty                                                                                                                                               |                                     | Part of the format; Tourpaq does not report these values                             |

***

## Child as the first passenger in a room

The first passenger in a room is reported in **Pax Name**, and counts as an adult. When that passenger is registered as a child:

* The child counts in **ADT**, not in **CHD**.
* The child is not in **Child Names** or **CHD Ages**.
* **Adult\_Ages** stays empty, so the age of this child is not reported.

Examples:

| Room                                                      | ADT | CHD | CHD Ages                    |
| --------------------------------------------------------- | --- | --- | --------------------------- |
| One child, no other passengers                            | 1   | 0   | (empty)                     |
| Two children; the first passenger is a child              | 1   | 1   | The age of the second child |
| One adult and one child; the first passenger is the adult | 1   | 1   | The age of the child        |

Rooms where the first passenger is an adult, and infants, are reported as before.

***

{% hint style="info" %}
The CHD Ages field is populated only when the reported room contains children; when the room has no children, the field is left blank. Each child's age is calculated on the check-out date of the actual hotel room reported, not on the booking date or check-in date.
{% endhint %}

Examples:

| Scenario                                             | CHD Ages reported                                              |
| ---------------------------------------------------- | -------------------------------------------------------------- |
| Room with adults only, no children                   | (empty)                                                        |
| Adults with an infant, no children                   | (empty) — the infant is reported under INF instead             |
| One adult and one child in the room                  | 10                                                             |
| Child's birthday falls during the stay (05–12 Nov)   | 10 (age already reached before check-out)                      |
| Child's birthday falls exactly on the check-out date | 12 (the age turned on the check-out day is reported)           |
| Hotel Only booking (no transport)                    | 10 (populated the same way as for transport + hotel bookings)  |
| Child cancelled from the room (amendment)            | (empty) — reverts to blank once no children remain in the room |

<figure><img src="../.gitbook/assets/23.09.2026_09.10.58_REC.png" alt=""><figcaption><p><em>The CHD Ages column is populated only for rows with children and left blank for adults-only or infant-only rows</em></p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.09.2026_09.12.41_REC.png" alt=""><figcaption><p><em>A hotel-only booking shows CHD Ages populated the same way as for combined transport-and-hotel bookings.</em></p></figcaption></figure>

<figure><img src="../.gitbook/assets/23.09.2026_09.13.43_REC.png" alt=""><figcaption><p><em>CHD Ages before and after cancelation</em></p></figcaption></figure>

The Hotel Manifest CSV file is a structured booking export used for supplier communication and operational synchronization.

The structure supports automated FTP reporting and enables MTS Globe to process hotel and travel services efficiently.
