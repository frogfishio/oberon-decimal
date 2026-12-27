# Limits

## digits-behind-the-point
- Value: 18
- Why: the largest power of ten in an INTEGER of 64 bits is 10^18. With 19 digits behind the point even the number 1 would not fit.
  With fewer, results of small units, such as shares of a coin, would lose digits.
- At the limit: `Make`, `Parse`, `Multiply`, `Divide` and `Quantize` return `ScaleLimit` and change no value.

## fixed-by-the-standard
- Value: 5, 18, 19, 21, 22, 56
- Why: an INTEGER of this Oberon has 64 bits, so at most 19 digits. A text has a minus and a point besides, together 21. A text of 22
  without zeros in front is always too long. 5 is half of ten. With smaller numbers results would be wrong.
- At the limit: nothing is lost. A number or a text with more digits gives `Overflow` or `ScaleLimit`.
