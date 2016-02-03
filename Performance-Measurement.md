##Performance measurement
Time needed to parse files in testFiles folder, 20 JavaScript files having approximately 14,000 lines.

### Nashorn

|Run |Time (ms)|
|:--:|--------:|
|1   |     1030|
|2   |      383|
|3   |      191|
|4   |      285|
|5   |      138|
|6   |      124|
|7   |      156|
|8   |       97|
|9   |      140|
|10  |       80|
|**Avg** |      **262**|

### Antlr Grammar
|Run |Time (ms)|
|:--:|--------:|
|1   |    13035|
|2   |      272|
|3   |      243|
|4   |      360|
|5   |      223|
|6   |      219|
|7   |      221|
|8   |      203|
|9   |      205|
|10  |      182|
|**Avg** |**1516**|

The slowness of the first run is caused by a need to build huge DFAs for highly ambiguous grammar. For example the DFA for an [assignmentExpression](https://github.com/tzezula/ecperftest/blob/memory/JsParsePerfTest/src/main/antlr4/ECMAScript6.g4#L419) has 1,210,870 ATNConfig instances after parsing the files in the testFiles folder. The rule ambiguity for `objectLiteral`, `arrayLiteral`, `IDENTIFIER`, `leftHandSideExpression` and `coverParenthesizedExpressionAndArrowParameterListis` can be seen on the following diagram of reachable parse trees.
![assignmentExpression](https://raw.githubusercontent.com/wiki/tzezula/ecperftest/images/assignmentExpression.png)