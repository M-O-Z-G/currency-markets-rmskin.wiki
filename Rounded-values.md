Some people asked me about rounding values in the skin. No reason to implement such behavior to the skin globally, as I think. But you may want to do it for some of your strings. It's possible with additional [Calc Measures](https://docs.rainmeter.net/manual/measures/calc/) for each label. Consider the example for the _price_ value in the first line:

```
[RoundedPrice1]
Measure=Calc
Formula=Round(mIndex1_Price,3)

[LabelPrice1]
Meter=STRING
MeasureName=mIndex1_Price
MeterStyle= sTextRight | sColorSet1
x=#Col2XPos#
Text=[RoundedPrice1]
```

Other five may be modified with the similar way.