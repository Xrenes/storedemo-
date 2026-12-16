# Face scan for the fitting room: plan

Status: built on 2026-12-16: the dummy first, the guided scan, and the QR link with codes that refresh. Faces are kept in memory only and are never saved. Not yet tested on real phones.

## The idea

A shopper puts their own face on the fitting-room model.

1. The website shows a QR code.
2. The shopper scans it with their phone, which opens a guided camera.
3. The website shows the face being built while the pictures are taken.
4. The finished face goes on the model, and the shopper tries on clothes.

Rules we have agreed:

- With no face scan, show only the shop dummy. No ready-made people.
- Hair can be approximate.
- The camera tells the shopper which part of the face to scan again.
- Changing clothes never shows an undressed body. A slower change is fine.

## What exists today

- **Avatars:** the fitting room opens on a ready-made person. Others, and two shop dummies, are in the Avatar tab.
- **Own avatar:** "Make your own avatar" uses height and weight. It has no face picture.
- **Face picture:** `aw26.html` has a place to store one and calls `setFace`, but `fitting.js` does not implement it.
- **Camera:** the page can already photograph garments. It has no face tracking and no QR code.

## Fixed: body showing during outfit changes

The old garment stayed on until the new one was ready, which was right. At the swap, the base T-shirt was removed at once, but the new garment was wiped in from the top over about half a second. The torso was missing or bare until the wipe finished.

The new garment now appears complete in the same frame that the old one goes. Any future transition effect must keep the body covered in every frame.

## Gaps in the idea, and what to do

| Gap | Recommendation |
|---|---|
| GitHub Pages only serves files, so it cannot pass a face from phone to computer. | Add a small hosted service to connect the two. |
| Face scans are sensitive personal data. | Ask for consent before the camera opens. Build the face on the phone and do not upload the photos. Offer a delete button and set a time limit on storage. |
| A copied QR code could put a stranger's face on someone's screen. | Make each code single-use, tied to one computer, and valid for a few minutes. |
| A shopper already on a phone cannot scan their own screen. | Open the camera directly on that phone. |
| The face may not match the neck and hands. | Take the skin tone from the scan, apply it to the body, and blend at the neck. |
| A scan can fail or be abandoned. | Keep the dummy on screen, and let the shopper retry or skip. |

## Screens

| Step | Website | Phone |
|---|---|---|
| Start | Dummy, with "Use my face" | |
| Connect | QR code, "Waiting for your phone" | Consent, then camera |
| Scan | Face preview that fills in after each picture | Guide, one angle at a time |
| Check | Finished face on the model | Use it, or scan a part again |
| Done | Fitting room with the shopper's face | "You can close this page" |

The website shows progress after each picture, not live video. This sends less data and keeps the camera feed private.

## Camera guide

Angles: front, left, right, chin slightly up.

| Check | Message |
|---|---|
| Wrong angle | "Turn a little to the left" |
| Too near or far | "Move closer" / "Move back" |
| Too dark or uneven | "Face the light" |
| Blurred | "Hold still" |
| Covered by hair, hand or glasses | "Uncover your forehead" |

An outline of the face turns green as each area is captured. Areas that fail stay marked, and only those are scanned again. MediaPipe Face Landmarker is a candidate for face position and angle. Light, blur and covered areas need checks of our own.

## Build order

1. ~~Keep the body covered during outfit changes.~~ Done.
2. Open on the dummy and hide the ready-made people. Keep the body size controls, because fit depends on them.
3. Build the guided scan on one phone, and implement `setFace`.
4. Add the QR connection and the progress view on the website.

## Decisions needed

- Which hosted service connects phone and computer?
- How long is a face kept, and is it only in the shopper's browser?
- What happens to avatars that shoppers have already made without a face?
- What is the minimum age, and how is a parent's consent handled?
