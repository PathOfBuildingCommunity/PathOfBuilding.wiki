## Constant OnFrame Errors

If PoB constantly crashes and the following statements are true:

* The errors messages are different, or appear at different points in the code
* You have a 13th or 14th Gen Intel Core desktop processor
* You have issues with other apps (optional)

Then try these potential fixes, one at a time:

* Reduce the performance core ratio to 54x
* Set the process affinity of PoB to only 1 core (23rd core for example)

Why?
* Widespread instability issues affecting 13th and 14th Gen Intel Core desktop processors have been confirmed, with reports indicating that high-end models (i7/i9 K-series) are particularly prone to rapid, irreversible degradation.  (from Google)

