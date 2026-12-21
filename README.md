# Calculate Pie Chart Percentage

A pie chart turns a set of values into slices of a circle, and every slice needs two numbers: its percentage of the whole and the angle that percentage occupies. Both come from one short calculation. If you would rather skip the arithmetic, a [pie chart percentage calculator](https://percentagedecreasecalculator.com/pie-chart-percentage-calculator/) returns the percentage and the angle together. This guide explains the method, works through examples, and points out the mistakes that make pie charts add up to 99% or 101%.

## What it means

Each slice of a pie chart represents one category's share of a total. The percentage says how large that share is out of one hundred, while the angle says how much of the circle to draw. Because a full circle contains 360 degrees and represents 100%, the two measures are locked together: every 1% of the total is worth 3.6 degrees. A category that is a quarter of the total therefore takes 25% and a right angle of 90 degrees. Percentages are what readers usually care about, since they compare categories at a glance, but anyone drawing the chart by hand, in a spreadsheet or in code also needs the angle for each slice.

## The formula

Two steps convert a raw value into a slice:

**Slice percentage = (slice value / total) x 100**

**Slice angle = slice percentage x 3.6 degrees**

The total is the sum of every category in the chart, in the same units as the slice value. Dividing gives the slice as a fraction of the whole, multiplying by 100 makes it a percentage, and multiplying that percentage by 3.6 converts it to degrees because 360 degrees divided by 100 percent equals 3.6 degrees per percent. Equivalently, you can multiply the fraction by 360 to get the angle directly.

## Examples

Imagine a survey of 120 people in which 30 chose a particular option. The slice percentage is 30 / 120 = 0.25, which is **25%**. The angle is 25 x 3.6 = **90 degrees**, exactly a quarter of the circle, as you would expect.

For a larger set of figures, suppose a department spends 450 of a 3,000 budget on equipment. The percentage is 450 / 3,000 = 0.15, or **15%**. The slice angle is 15 x 3.6 = **54 degrees**. Checking the remaining categories in the same way should produce percentages totalling 100% and angles totalling 360 degrees, which confirms that nothing has been missed or double-counted.

## How to use it

Add up all the category values first to get the total, then take one category at a time. Enter the slice value and the total value into the calculator on this page and press Calculate to see the percentage and its angle. Repeat for each slice, keeping the same total every time. When you draw or label the chart, use the angles to size the slices and the percentages as labels. Finally, add your percentages: they should come to 100%, allowing a small rounding difference, and the angles should come to 360 degrees.

## Common mistakes

Dividing by the largest slice instead of the total is a common error, and it exaggerates every category, sometimes past 100%. Another is leaving a category out of the total, perhaps an "other" group or a handful of non-responses, which inflates all the slices that remain. Rounding causes the most visible problems: if each label is rounded to a whole number independently, the printed percentages may total 99% or 101% even though the underlying fractions are correct. Keep one decimal place, or adjust the largest slice by the odd point and note that figures are rounded, so the chart does not look careless.

## FAQs

### How do I convert a pie chart percentage to an angle?

Multiply the percentage by 3.6. For example, 10% becomes 36 degrees and 40% becomes 144 degrees. To go the other way, divide the angle by 3.6, or divide it by 360 and multiply by 100.

### Should pie chart percentages sum to 100%?

Yes, provided every category is included and each person or item belongs to exactly one category. If the total is 99% or 101%, rounding is the usual culprit; if it is far from 100%, a category is missing or overlapping.

### When is a pie chart a poor choice?

Pie charts struggle with many categories, with slices of very similar size, and with values that do not form parts of a meaningful whole. In those cases a bar chart compares values more accurately and is easier to read.

## Conclusion

A pie chart slice is simply a part-to-whole percentage with an angle attached: divide the slice value by the total, multiply by 100 for the percentage, then multiply by 3.6 for the degrees. Keep the total complete, round thoughtfully, and your slices will fill the circle exactly.
