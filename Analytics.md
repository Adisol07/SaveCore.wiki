# Analytics
## New optimalization that first comes with release 1.0.0-005:
### Compressed Mode:
Compressed Mode is big game changer when you are handling many values inside your .save file.. but how much?
We did some testing.. here are results: (B = bytes)

    100(99):
      Off = 2 472 B
      On  = 2 018 B
    1 000(999):
      Off = 29 472 B
      On  = 23 618 B
    100 000(99 999):
      Off = 3 477 471 B
      On  = 2 688 617 B

When we were testing we used one-less to not have round numbers.. off means CompressedMode=false.. on means CompressedMode=true.
In smaller files it is irelevant.. but in big files it makes big change because this don't only mean that it will result in smaller file but the software will run faster.. which is usually better..
