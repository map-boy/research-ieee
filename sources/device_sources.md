# Device / affordability sources (checked against the primary document)

## GSMA (2025). The State of Mobile Internet Connectivity 2025: Affordability of Internet-Enabled Handsets and Data. PDF, 37 pp., created 2025-10-10.
URL: https://www.gsma.com/somic/wp-content/uploads/2025/11/The-State-of-Mobile-Internet-Connectivity-2025-Affordability-of-Internet-Enabled-Handsets-and-Data.pdf
Downloaded and read 2026-12-13. Quotes, p. 20 (data year 2024):
- "the affordability of an entry-level device across LMICs is 16% of average monthly income overall, it is equivalent to 36% of average monthly income for the poorest 40%. For the poorest 20%, it would account for 48% of average monthly income."
- "In Sub-Saharan Africa, home to a quarter of the unconnected population, an entry-level device accounts for 87% of average monthly income for the poorest 20%."
- Careful: "In Sub-Saharan Africa, the median was 14% ... and 33% for the poorest 40%" on the same page is about 20 GB of DATA, not devices.
- "the cost of an entry-level, internet-enabled handset in LMICs accounts for 23% of monthly income for women, compared to 12% for men."

## GSMA press release, 21 Oct 2025, Kigali: "GSMA and Leading African Operators Propose Minimum Requirements for Affordable 4G Smartphones"
URL: https://www.gsma.com/newsroom/press-release/gsma-and-leading-african-operators-propose-minimum-requirements-for-affordable-4g-smartphones/
Downloaded and read 2026-12-13. Operators: Airtel, Axian Telecom, Ethio Telecom, MTN, Orange, Vodacom (Handset Affordability Coalition).
- "GSMA Intelligence estimates that a $40 smartphone could bring mobile internet within reach for an additional 20 million people in Sub-Saharan Africa, while a $30 handset could enable up to 50 million to get connected."
- Says requirements cover "memory, RAM, camera quality, display size, battery performance" but the page gives NO actual RAM/storage numbers.

## Not verified (do not cite yet)
- GSMA 2026 press release on the "AI divide" / memory costs: site returned HTTP 403.
- Memory price rises (TrendForce, Counterpoint, Omdia) only seen in news summaries.
- STILL MISSING for the forecast: a time series of RAM / CPU speed in low-cost Android phones.

## Android Compatibility Definition Document (CDD), Google — primary, read 2026-12-13
URLs: https://source.android.com/docs/compatibility/<v>/android-<v>-cdd for v = 8.1, 9, 10, 11, 12, 13, 14, 15, 16 (all HTTP 200).
Section 7.6.1, handheld minimum "memory available to the kernel and userspace":
- 32-bit only: 416 MB (up to qHD), 592 MB (HD+), 896 MB (FHD), 1344 MB (QHD)  [H-1-1..H-4-1]
- any 64-bit ABI: 816 MB (qHD), 944 MB (HD+), 1280 MB (FHD), 1824 MB (QHD)  [H-5-1..H-8-1]
- These values are IDENTICAL in the CDDs for Android 9, 10, 11, 12, 13, 14, 15 and 16 (my parser did not find this H-table in the 8.1 page).
- Android 13 text: [7.6.1/H-0-2] MUST return "true" for ActivityManager.isLowRamDevice() when there is less than 1GB of memory available to the kernel and userspace; devices with <=1GB MUST declare android.hardware.ram.low.
Use in the paper: the official floor is flat over 2018-2025, so it is NOT a device trend. It only bounds the worst case (~0.8-1.8 GB on 64-bit).
Android Go (Go edition) RAM ceilings (1 GB -> 2 GB -> up to 4 GB?) are NOT in the CDD; they are only in secondary sources so far. Unverified.
