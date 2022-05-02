A trace classifier is a module that can be used to analyze power traces of unknown devices, which the user wants to classify based on the reference profiles database. The Trace classifier uses the reference profiles database to exhaustively search through all of the smart cards and cryptographic operations from the database to find known operations. Based on the results the user can generate reports with the SCRUTINY framework. As the trace classifier uses reference profiles, its functionality is directly related to the Traces comparer module. 

![TraceClassifier.png](https://raw.githubusercontent.com/martinftlsx/scrutiny-power-traces-analyzer/main/Images/TraceClassifier.png)

### Usage

```
classify
    -t Path to the trace to classify.
    -c Path to the configuration.
    -p Probability value for t-distribution.
    -j Sliding window jump to make similarity search faster.
    -g Flag to use the graphic card.
```

### Output configuration JSON

| **Parameter** | **Description** |
| ------------- | --------------- |
| _card_code_ | Unique identification of the smart card analyzed reference profile. |
| _operations_results_ | Result for each operation. |
| **Attribute _operations_results_ for one particular operation** |
| _operation_code_ | Unique identification of operation  |
| _similarity_intervals_ | Intervals in which the operations are recognized. |
| _visualized_operations_ | Path to the image, where are the operations highlighted on the trace. |
| **Attribute _similarity_intervals_ for one particular operation** |
| _similarity_value_ | Result of the comparison pipeline. |
| _similarity_value_type_ | Type of the comparison pipeline. |
| _time_from_ | Beginning of the time interval. |
| _time_to_ | End of the time interval. |
| _indexes_compared_ | Count of the compared indexes. |
