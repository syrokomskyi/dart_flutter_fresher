## Capability map

| Member | Kind | Description |
| --- | --- | --- |
| `Appraiser` | class | Grades TLDs and domains against one suitability table. Construct directly with custom data or through a named factory such as `Appraiser.personalBusinessCard()`. |
| `Appraiser.appraiseTld` | method | Returns the `Grade` of one TLD or ending, or `null` when the ending is not in the table. |
| `Appraiser.appraiseDomain` | method | Grades a full domain by matching its longest known ending, including second-level endings such as `com.au`. |
| `Appraiser.filter` | method | Returns the endings carrying any of the given grades, grouped by grade and sorted. |
| `Appraiser.fit` | getter | Endings graded `YES`, `Yes`, or `yes`. |
| `Appraiser.unfit` | getter | Endings graded `NO`, `No`, or `no`. |
| `Appraiser.rated` / `unrated` | getters | Endings with or without an explicit grade. |
| `Grade` | enum | Seven ordered grades: `YES` > `Yes` > `yes` > `unrated` position aside, `NO` > `No` > `no` descending. |
| `Suitability` | enum | The documented use cases; `personalBusinessCard` is the table shipped with the package. |
| `endingsGrade` | constant map | The bundled per-ending grades for the personal-business-card suitability. |
