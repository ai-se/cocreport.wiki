## Reviewer - 2

### 1) Results based on suggested measure
The suggested measure by the reviewer was 
```
Error = absolute((Actual^2 - Predicted^2)/(Actual^2 - Average^2))
```
where `Actual` is the true value of effort, `Predicted` is the computed value of effort and `Average` is the mean effort in the training set.
- [Section 4.1 Cocomo vs Just Lines of code](https://github.com/ai-se/cocreport/wiki/4.1---Redo)
- [Section 4.2 Cocomo vs Standard Other Methods](https://github.com/ai-se/cocreport/wiki/4.2-Redo)
- [Section 4.3 Cocomo vs Simpler Cocomomo](https://github.com/ai-se/cocreport/wiki/4.3-Redo)
- [Section 4.4 Cocomo with Incorrect Size Estimates](https://github.com/ai-se/cocreport/wiki/4.4-Redo)


Based on the results, we can see that on changing the error measure the order of the methods changes slightly but the conclusion still remains the same that
- Section 4.1 - Local Calibration(COCONUT) is still the most preferred method over both naive COCOMO2 and simple linear regression using just lines of code as the predictor.
- Section 4.2 - Cocomo and Coconut still outperforms standard methods like CART and k-Nearest Neighbors
- Section 4.3 - Reducing columns by half and rows to 8 gives almost similar results to Cocunut with a lesser accuracy sane as that suggested when MRE was used.
- Section 4.4 - Parametric Estimation method being recommended is not effected by noise upto 50% in KLOC.