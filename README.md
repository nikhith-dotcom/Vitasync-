# Vitasync

NFC card and Arduino scanner with a doctor-verified web dashboard for drug-interaction safety.

## Problem
Patients often forget their medicines or don't carry their medical history. Doctors can then prescribe drugs that interact badly with what the patient already takes.

## Solution
A patient taps an RFID/NFC card on an Arduino-based scanner connected to the doctor's PC. The patient summary opens instantly on the website, showing details, medical history and current medications. Only doctors can add or edit patient data.

## How it works
1. Patient taps the card on the scanner
2. Arduino reads the card ID and sends it to the PC over USB
3. The web dashboard opens that patient's summary
4. The doctor prescribes safely and the summary updates

## Hardware
- Arduino Uno
- RC522 RFID reader
- RFID card/tag

## Software
- Web dashboard (Netlify)
- Firebase Firestore for patient data

## Links
- Live website: https://calm-sprinkles-9c01f1.netlify.app
- Presentation: [Vitasync_Presentation.pdf](Vitasync_Presentation.pdf)
- Arduino code: [Vitasync.ino](Vitasync.ino)

## Team Synapse Health
Niikith R, Devaraja R, Ankur Kumar, Gajendra Yadav.
