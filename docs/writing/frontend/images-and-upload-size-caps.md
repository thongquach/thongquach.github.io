---
date: 2026-07-14
tags:
  - Frontend
  - Performance
---

# Image uploads: size and dimension caps, compression, CDN delivery

**Date:** 2026-07-14 to 2026-09-17

How one oversized image caused a storage egress bill, and how the response evolved from a 5 MB cap to a plan with a smaller cap, dimension limits, CDN delivery and a backend check.

```mermaid
timeline
    title Image upload caps
    2026-07 : Egress cost spike from one oversized image : 5 MB cap added to the shared uploader
    2026-09 : Huge brand logo hangs a page via an uncapped path : Plan for 1 MB cap, dimension limit, CDN and backend check
```

*The first cap covered the shared uploader; the September hang showed an uncapped path remained.*

## Part 1: the egress incident (July 2026)

**What happened.** The SRE team reported a large increase in S3 data-transfer-out cost. The cause was a single 34 MB image, uploaded through the email asset library, being downloaded repeatedly through its raw S3 URL.

**Findings**

- **Resolution was the culprit, not file size as such.** The image was 7239 x 5432 px. Scaling it down by 4x on each side (1810 x 1358) brought it to about 0.5 MB and it still looked sharp.
- **1 MB is a realistic target.** Typical merchant images are 2-3 MB, but 0.5 MB at reduced resolution proved that 1 MB is enough for nearly every use if cost is the concern.
- **A compression service is the missing piece.** Most apps compress images on upload. This one did not.

**Is the resize layout-safe?** Checked against the HTML actually sent: the image appeared in exactly two email template versions, and both pin the rendered width in the markup (510 px and 300 px, `height:auto`). The aspect ratio is unchanged and 1810 px is still about 3.5x the widest render, so nothing shifts and the image stays sharp. A test send after the swap is a formality.

**Actions taken**

- Added a **5 MB file cap** in the shared uploader on the web apps, as a first step. It can be lowered later after testing.
- Proposed a billing or S3 request-metrics alarm on the bucket so the next spike is caught early.
- Noted that serving images through a CDN instead of S3 is a combined frontend and backend change. Legacy images are still served from S3 and could break on a naive switch.

**Verification done by hand** (each rejected a file over 5 MB with "File must be smaller than 5 MB", and small files still uploaded):

| Surface | Result |
| --- | --- |
| Email template media and asset library upload | Blocked over 5 MB |
| Email editor hero background | Blocked; a 2.5 MB image uploads and renders |
| Survey builder logo and image upload | Blocked; small image goes through the cropper. One guard covers roughly ten builder surfaces sharing one uploader |
| Profile avatar (four uploaders) | Blocked |
| Chat widget brand logo | Blocked; small logo uploads |
| Inbox internal comments | Oversized image filtered with a toast; 2.5 MB attaches and sends |
| Chat widget attachments | Still allowed over 5 MB. Flagged for a check on staging (possibly a deployment problem) |

## Part 2: a huge logo hangs a page (September 2026)

A support account's Locations Overview page hung. One cause was a brand logo of 17717 x 11772 px (about 834 MB decoded) that bypassed the 5 MB cap through a different shared image-upload path. That shared path had intentionally not received the cap, because some pages might legitimately need more than 5 MB.

Looking back, a global 5 MB cap made sense. It was still not the real fix, because only the brand logo had been caught. Profile pictures, asset library images and user attachments have the same exposure.

**Proposal (supersedes the 5 MB end state)**

1. Add the 5 MB cap globally now, then **lower it to 1 MB plus a dimension limit**. Dimensions matter because a small file can still decode into a huge bitmap.
2. **Serve assets through a CDN instead of S3.** Downloads are faster and cheaper.
3. **Add a backend cap.** Users can bypass any frontend check.
4. **Decode thumbnails at 2x the display size** instead of the full bitmap. An avatar thumbnail component does this and improves performance for existing high-resolution logos.

## Takeaways

- Cap both **bytes and pixels**. File size is a proxy; decoded size is what hurts the browser, and raw delivery size is what hurts the bill.
- Put the guard in the **shared uploader**, then audit every upload path that does not use it.
- **Enforce on the server** as well. A frontend-only cap is a convenience, not a control.
- **Compress and resize on upload** rather than asking merchants to do it.
- **Serve via a CDN** and alarm on egress so the next anomaly is a metric, not an invoice.

Sources: Slack #frontend-devs (2026-07-14); Slack #devs (2026-09-16 to 2026-09-17).
