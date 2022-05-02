Implementation of the CO template finder functionality was inspired by the paper [Semi-Automatic Locating of Cryptographic Operations in Side-Channel Traces](https://tches.iacr.org/index.php/TCHES/article/view/9300). The idea of the module is to find cryptographic operations in the power traces based on the inner structure. The functionality is based on the statement of the operations pattern and the lengths of the separate subsequences following which the module can find the operations.

![COTemplateFinder.png](https://raw.githubusercontent.com/martinftlsx/scrutiny-power-traces-analyzer/main/Images/COTemplateFinder.png)

```
cotemp
    -t Path to the trace to analyze.
    -c Path to the configuration.
    -g Flag to use the graphic card.
    -j Sliding window jump to make similarity search faster.
```

```
peaks
    -c Path to the configuration which is the output of command cotemp.
    -n Expected number of cryptographic operations based on the created template.
    -p Probability value of the t-distribution.
    -j Same jump parameter as in the cotemp command.
```


### _cotemp_ action input JSON configuration

| **Parameter** | **Description** |
| ------------- | --------------- |
| _mask_ | The pattern that represents the expected order of subsequences (i.e. repeating the same subsequence four times XXXX). |
| _mask_elements_ | Specification of the separate elements of the mask. |
| **Attribute _mask_elements_ for one particular element** |
| _mask_element_ | Character representing subsequence of the mask. |
| _times_ | Possible lengths of the subsequence. |

### _cotemp_ action output JSON configuration

| **Parameter** | **Description** |
| ------------- | --------------- |
| _ideal_operation_length_time_ | Execution time of the template. |
| _ideal_operation_length_ | Number of template samples. |
| _real_trace_path_ | Path to the whole trace. |
| _operation_template_path_ | Path to the operation template. |
| _template_image_path_ | Path to the image of the operation template. |
| _partial_results_ | Paths to the partial results visualizations. |
| _used_config_ | Input configuration with structure from the input. |

### _peaks_ action output JSON configuration

| **Parameter** | **Description** |
| ------------- | --------------- |
| is_match | Boolean value whether the expected number of operations is equal to the found number of operations. |
| expected_n | Expected number of operations. |
| real_n | Real number of operations. |
| all_candidates | Correlations of all candidates. |
| chosen_candidates | Correlations of chosen candidates based on the confidence intervals. |
| confidence_coefficient | User-defined probability value of the distribution function. |
| confidence_interval_lower_bound | Lower bound of the confidence interval. |
| starting_times | Starting times of the chosen candidates. |
| n_visualizations_image_path | Path to file with visualized |
| cotemp_correlation_path | Correlation for each starting index of the sliding window CSV file. |
| cotemp_correlation_image_path | Path to visualization of the correlations. |