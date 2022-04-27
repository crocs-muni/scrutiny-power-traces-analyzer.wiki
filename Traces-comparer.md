Traces comparer serves to create refrence profiles of smart cards based on the measured power traces and also has functionality to compare the reference profile with newly measured profile. The reference profile represents the correct power traces of power traces measured by some trusted authority or laboratory. The end-user measures power traces of the cryptographic operations on the purchased smart card. The user can use [the dedicated applet](https://github.com/crocs-muni/SPA-JavaCard-Applet) and [the cryptographic operations extractor](https://github.com/crocs-muni/SPA-Cryptographic-Operations-Extractor) [2]. After extraction of the of the power traces the user can compare his operations with the reference.

![TracesComparer.png](https://raw.githubusercontent.com/martinftlsx/scrutiny-power-traces-analyzer/main/Images/TracesComparer.png)

### Usage

```
createref
    -c Path to the configuration.
    -o Output folder.
```

```
compare
    -c Path to the reference profile JSON.
    -n Path to the new card configuration, which the user wants to compare.
```

### Input configuration JSON

| **Parameter**  | **Profile** | **Description** |
| -------------- | ----------- | --------------- |
| _card_code_ | R/C | Unique identification of the card. |
| _pipelines_ | R | Code names of pipelines used to preprocess and compare the operations’ power traces (pep, pcp, pdtwp). |
| _custom_parameters_ | R | Additional parameters, structured as a list of parameter name and value pairs, that can be passed to the pipelines used in the context of the whole card. |
| _operations_ | R/C | Defined cryptographic operations that should be used to create reference profile or comparison. |
| _created_by_ | R | Information about the creator of the reference or comparison profile. |
| _additional_info_ | R | Additional information about the profile. |
| **Attribute _operations_** |
| _operation_code_ | R/C | Unique identification of cryptographic operation usually the name of the Java Card crypto algorithm. |
| _custom_parameters_ | R | Additional parameters that can be passed to the pipelines and override the more general parameters, used in the context of the operation. |
| _file_paths_ | R/C | Names of files that must be in the in the same folder as the traces. |
| **Attribute _custom_parameters_** |
| _parameters_ | R | List containing parameter and value pairs in string form. |

### Output configuration JSON

| **Parameter**  | **Profile** | **Description** |
| -------------- | ----------- | --------------- |
| card_code | R | Unique identification of the smart card passed from the input. |
| custom_parameters | R | Additional parameters used in the comparison pipelines, taken from the input. |
| results | R/C | Resulting comparisons between defined cryptographic operations that are used to create the reference or comparison profile. |
| created_date | R | Date when was the reference profile created. |
| created_by | R | Information about the creator of the reference or comparison profile. |
| additional_info | R | Additional information about the pro-file. |
| **Attribute _results_** |
| _operation_code_ | R/C | Unique identification of cryptographic operation from the input configuration. |
| _custom_parameters_ | R | Additional parameters taken from the input, overriding the global custom parameters. |
| _comparisons_ | R/C | Comparisons of each operation operation. |
| _operation_traces_paths_ | R/C | Names of files that must be in the in the same folder as the traces. |
| _execution_times_ | R/C | Execution times of the operation. |
| _operation_present_ | C | Determines if the operation is present during comparison process if the operation is in the reference profile. |
| **Attribute _comparisons_ for one particular operation** |
| _pipeline_ | R/C | Pipeline code name. |
| _metric_type_ | R/C | Distance metric or correlation. |
| _pipeline_comparisons_ | R/C | Comparisons of one particular operation for each pipeline. |
| **Attribute _execution_times_** |
| _unit_ | R/C | Unit of the execution time (ms). |
| _time_ | R/C | Time of the operation’s execution. |
| **Attribute _pipeline_comparisons_ of one particular pipeline** |
| _distance_ | R/C | Output number of the comparison step for the pipeline. |
| _file_path_ | R/C | Path to image which visualizes the comparison. |
