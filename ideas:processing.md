| Datatype of `row` | Datatype of `column`                   | Visualization        | Notes |
|-------------------|----------------------------------------|----------------------|-------|
| *                 | `place`                                | Map                  | [schema.org/Place](https://schema.org/Place), [WKT](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry), GeoJSON, [MapLibreComponent](https://gravio-la.github.io/graviola-crud-framework/?path=/docs/components-maplibrecomponent--docs) |
| *                 | [`place`, `heading`, `speed`]          | Map with vectors     |       |
| `event`           | `date`\|`time`\|`period`               | Calendar, Timeline   | [schema.org/ScheduleAction](https://schema.org/ScheduleAction), [Stundenplan-Beispiel](https://github.com/johannesloetzsch/stundenplan) |
| `task`            | [`date`, *`duration`*, `state`]        | Kanban, Gantt        |       |
| `person`          | [`name`, *`image`*]                    | CV / "wanted" poster |       |
| `edge`            | [`node`1, `node`2]                     | Graph                | [force-graph-demo](https://github.com/gravio-la/force-graph-demo) |
| `node`            | connected `node`s \| `edge`s           | Graph                |       |
| `relation`        | [`entity`1, `entity`2]                 | ER-Diagram           |       |
| `entity`          | related `entity`s \| `relation`s       | ER-Diagram           |       |
| `state`           | transitioned `state`s \| `transition`s | State-Diagram        |       |
| `host`            | connected `host`s \| `connection`s     | Network-Graph        |       |