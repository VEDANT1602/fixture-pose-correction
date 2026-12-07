# Marker spacing for two-point fixture headings

On 32 held-out stops from the Denso robot and Sony camera in Tabb and Ahmad Yousef's DS1 dataset, moving the marker pair from one checkerboard cell apart to three reduced mean heading disagreement against both references.

| Distance between corners | Robot-pose reference | Optical reference from other rows |
| --- | ---: | ---: |
| 28.5 mm | 0.377° | 0.390° |
| 85.5 mm | 0.140° | 0.110° |
| 199.5 mm | 0.111° | 0.081° |

Moving to 85.5 mm improved agreement at 25 of 32 stops against the robot reference and 26 against the optical reference. The extra 114 mm bought about 0.03° on average. The references agreed about spacing, but gave different rankings for smoothing at the shortest span. The measured quantity is the heading of the projected segment in the image plane. [Stop-level errors](study/robot_bench_errors.csv) · [Reference comparisons](study/reference_summary.csv) · [Dataset credits](study/SOURCES.md)

`python study/verify.py` rebuilds the comparisons from the released errors using the standard library. The [study instructions](study/README.md) cover returning to the source images. The original fixture simulation remains at the root.

Robot-camera measurement report by Vedant Thaker. [Edition history](study/PREPARATION.md) · [Technical-report catalog](https://github.com/VEDANT1602/research-library/blob/main/CATALOG.md)

[Paper (PDF)](manuscript.pdf) · [Editable text](manuscript.md) · [Methods and study files](study/README.md) · [Manuscript history](study/VERSION.md)

[Author-owned software license](LICENSE) · [Third-party terms](LICENSING.md) · [Previous version](https://github.com/VEDANT1602/fixture-pose-correction/tree/64e2d55e15131c088588c1c377115ac360749915)
