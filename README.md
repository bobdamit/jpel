# JPEL: JSON Process Execution Language

[![npm](https://img.shields.io/npm/v/@rockscience/jpel)](https://www.npmjs.com/package/@rockscience/jpel)

JPEL describes processes as JSON: checklists, data collection and quality
control. A process **definition** lists activities (forms for people,
JavaScript computations, API calls, jobs for devices, waits for other systems)
and how to move between them. An engine turns a definition into a **run** (a
process instance), which collects the data and records what happened.

This repository holds the specification (this file), the JSON Schemas and
sample processes. It defines the language and its data types; it does not
include an engine, and any engine can be built to run JPEL definitions. The
schemas and samples are published to npm as
[`@rockscience/jpel`](https://www.npmjs.com/package/@rockscience/jpel)
(`npm install @rockscience/jpel`); see [Using the schema](#using-the-schema).

- [Quick example](#quick-example)
- [Process definition](#process-definition)
- [Activities](#activities)
- [Due times](#due-times)
- [Fields](#fields)
- [Code and expressions](#code-and-expressions)
- [Templates](#templates)
- [Pass and fail](#pass-and-fail)
- [Runs](#runs)
- [Events](#events)
- [Using the schema](#using-the-schema)
- [Changes from the earlier markup](#changes-from-the-earlier-markup)

## Quick example

```json
{
  "id": "hello-world",
  "name": "Hello World",
  "start": "main",
  "variables": [
    { "name": "greeting", "type": "text" }
  ],
  "activities": {
    "main": {
      "type": "sequence",
      "activities": ["askName", "greet", "end"]
    },
    "askName": {
      "type": "human",
      "prompt": "What is your name?",
      "fields": [
        { "name": "userName", "type": "text", "label": "Your name", "required": true }
      ]
    },
    "greet": {
      "type": "compute",
      "code": "vars.greeting = `Hello, ${acts.askName.userName}!`;"
    },
    "end": {
      "type": "terminate",
      "reason": "Greeted"
    }
  }
}
```

A run starts at `main`, asks for a name, computes a greeting into the process
variable `greeting`, and ends.

## Process definition

| Key | Required | Meaning |
|---|---|---|
| `id` | yes | Unique ID (letters, digits, `_`, `-`) |
| `name` | yes | Display name |
| `description` | | |
| `start` | yes | ID of the first activity |
| `activities` | yes | Map of activity ID to activity |
| `variables` | | Process variables: `{ name, type, description?, defaultValue? }`. Code reads and writes them as `vars.<name>`. |
| `properties` | | Run properties: `{ id, name, defaultValue?, required?, includeInSummary? }`. Code reads and writes them as `props.<id>`; they are shown with each run. `props.title` names the run. A run can't start without a value for a `required` property ([Starting a run](#starting-a-run)). |
| `dataGenerators` | | Value generators, such as serial numbers, that fields can use ([below](#data-generators)) |
| `due` | | How long a run should take ([Due times](#due-times)) |

Activity IDs are the keys of `activities` and use the same characters as the
process ID. Wherever a definition refers to an activity (`start`, a sequence's
`activities`, a switch's targets) it uses the bare ID.

A definition has no version number. An engine should pin each run to the
definition it started from (for example, by storing a content-addressed
snapshot), so
editing a definition never changes runs already under way.

## Activities

Every activity has a `type` and may have a `name` and `description`. An `id`
key is optional and, if given, must equal the activity's key.

| Type | Does |
|---|---|
| `human` | Shows a form and waits for a person to submit it |
| `compute` | Runs JavaScript |
| `api` | Makes an HTTP request, then optionally runs JavaScript on the response |
| `job` | Has a job for a device or another system, and waits until that has fetched it |
| `receive` | Waits for another system to send values |
| `sequence` | Runs activities in order, and may [keep a condition](#keeping-a-condition) meanwhile |
| `switch` | Chooses the next activity |
| `terminate` | Ends the run |

An engine refuses a definition that uses an activity type, or a `keep`, that
it doesn't support. It must not skip it: a run that silently didn't wait,
didn't ask or didn't watch would record things that didn't happen.

### human

```json
"capsuleData": {
  "type": "human",
  "name": "Capsule Data",
  "prompt": "Measure the capsule:",
  "fields": [
    { "name": "frontCapacitance", "type": "number", "label": "Front capacitance", "units": "pF", "required": true },
    { "name": "backCapacitance", "type": "number", "label": "Back capacitance", "units": "pF", "required": true }
  ]
}
```

`prompt` is shown above the form; `fields` are described [below](#fields).
The submitted values are the activity's values: `acts.capsuleData.frontCapacitance`.
A human activity may have a [`passWhen`](#pass-and-fail) and a
[`due`](#due-times).

### compute

```json
"generateTitle": {
  "type": "compute",
  "code": [
    "const facts = acts.commonFacts;",
    "props.title = `${facts.customerName}-${facts.micBuildNumber}`;"
  ]
}
```

`code` is JavaScript, either one string or an array of lines (joined with
newlines). If the code returns an object, its keys become the activity's
values (`return { buildCode }` makes `acts.generateBuildCode.buildCode`). A
compute activity needs `code`, a `passWhen`, or both.

### api

```json
"fetchCountry": {
  "type": "api",
  "method": "GET",
  "url": "https://api.worldbank.org/v2/country/{{acts.askCountry.isoCode}}",
  "headers": { "Accept": "application/json" },
  "queryParams": { "format": "json" },
  "expectedStatus": [200],
  "retries": 2,
  "timeout": 30,
  "code": "const body = response.data; const country = body?.[1]?.[0]; if (!country) { const problem = body?.[0]?.message?.[0]?.value; throw new Error(problem ? 'World Bank API: ' + problem : 'No country found for that code'); } return { capital: country.capitalCity };"
}
```

| Key | Meaning |
|---|---|
| `method` | `GET`, `POST`, `PUT` or `DELETE` (required) |
| `url` | Request URL (required) |
| `headers`, `queryParams` | Maps of strings |
| `body` | JSON request body |
| `expectedStatus` | Status codes that count as success (default `[200]`) |
| `retries` | Extra attempts after a failure (default 0) |
| `timeout` | Seconds (default 30) |
| `code` | Runs after a successful request; sees the result as `response` (`status`, `statusText`, `headers`, `data`) |
| `passWhen` | See [Pass and fail](#pass-and-fail) |

`url`, `headers`, `queryParams` and the strings in `body` may contain
[templates](#templates).

### job

Has a job for a device, or for any other system that can only ask: a board on
the bench, behind a router, that nothing outside can call. The run waits
until the device has fetched the job.

```json
"startShake": {
  "type": "job",
  "name": "Start the shake test",
  "to": "shaker",
  "prompt": "The shake table starts by itself. Keep your hands off it.",
  "body": { "seconds": 300, "unit": "{{props.title}}", "resultUrl": "{{receive.shakeResult}}" },
  "timeout": "PT5M"
}
```

| Key | Meaning |
|---|---|
| `to` | Required. Who the job is for: a name the engine knows (letters, digits, `_`, `-`) |
| `prompt` | What people see while the run waits |
| `body` | The job, as JSON. Its strings may contain [templates](#templates) |
| `timeout` | How long to wait, as a duration like `receive`'s. Without one, the engine's own limit applies: a job isn't kept forever |

When the run reaches a job activity, the activity is `running` and the run
waits. When the device asks what there is to do, it gets the `body`, and that
completes the activity. How it asks and shows who it is, is up to the engine.

- **A job is given out at most once.** An engine records that the job was
  fetched before the device can act on it. When the answer gets lost, the job
  isn't done; it's never done twice.
- **A job is there only while the run waits at the activity.** A device that
  asks later, or after the run was cancelled, gets nothing, so nothing starts
  because of something long ago.
- If the `timeout` passes first, the activity's status becomes `timeout` and
  the run fails, as with `receive`.
- An engine may let a person go on without the device.

What the device finds out comes back to a `receive` activity after it: the job
says where to send it. Doing that `receive` activity again takes the job
again, because the device did its work and waits for nothing. A job without a
result needs no `receive` activity.

`job` is not for safety. An emergency stop, a guard or an interlock has to
work without the engine and without a network.

This type was called `send` in version 1.3.0, and is otherwise the same.

### receive

Waits for another system to send values, as a human activity waits for a
person: a lab's result, a payment, a sensor reading.

```json
"labResult": {
  "type": "receive",
  "name": "Oil analysis result",
  "description": "The lab sends its result when the sample has been tested",
  "fields": [
    { "name": "sampleId", "type": "text", "required": true },
    { "name": "ironPpm", "type": "number", "units": "ppm", "required": true },
    { "name": "reportUrl", "type": "text" }
  ],
  "timeout": "P14D",
  "code": "return { worn: received.ironPpm > 100 };",
  "passWhen": "!acts.labResult.worn"
}
```

| Key | Meaning |
|---|---|
| `fields` | The values it expects, described as for a human activity ([Fields](#fields)) and checked the same way |
| `timeout` | How long to wait, as an ISO 8601 duration in weeks, days, hours, minutes and seconds: `"PT30M"`, `"PT8H"`, `"P14D"`, `"P1DT12H"`. No limit if absent. Years and months aren't allowed (their length varies). |
| `code` | Runs when values arrive; sees them as `received` |
| `passWhen` | See [Pass and fail](#pass-and-fail) |
| `due` | See [Due times](#due-times) |

Unlike `api`'s `timeout`, which is in seconds, this one is a duration,
because these waits run to days.

When the run reaches a receive activity, the activity is `running` and the
run waits. The other system sends a JSON object keyed by field name, like a
form's submission. How it sends it (a URL, a queue, who may send) is up to
the engine; the [template](#templates) `{{receive.<id>}}` gives the
activity's address, so an `api` activity can pass it on.

- Values that break the fields' rules ([Values](#values), `required`, `min`
  and `max`, `pattern`, `options`) are refused, the sender is told why, and
  the activity keeps waiting.
- Valid values complete the activity. The fields' values become the
  activity's values (`acts.labResult.ironPpm`); then `code` runs, and the
  keys of an object it returns are added to them (a key with a field's name
  replaces that field's value); then `passWhen` is evaluated.
- `received` is the whole object that was sent, so code can also read keys
  that aren't fields, such as the details of a payload the other system
  can't change. Those keys aren't kept unless the code returns them.
- Values sent before the run reaches the activity, or after it has
  completed, are refused.
- If the `timeout` passes first, the activity's status becomes `timeout` and
  the run fails, as it does when any activity fails.
- An engine may also let a person enter the values, for example while the
  other system is down. They are checked the same way.

The usual pattern is to ask, then wait: an `api` activity sends the request
and says where to send the answer.

```json
"sendSample": {
  "type": "api",
  "method": "POST",
  "url": "https://lab.example.com/samples",
  "body": { "boat": "{{props.title}}", "resultUrl": "{{receive.labResult}}" },
  "expectedStatus": [202]
}
```

### sequence

```json
"main": { "type": "sequence", "activities": ["collect", "check", "finish"] }
```

Runs each activity in turn. When the last one completes, the sequence
completes and its parent continues.

#### Keeping a condition

A sequence may have a `keep`: a condition that has to stay true while its
activities are done.

```json
"warm": {
  "type": "sequence",
  "name": "Cure at 40 C",
  "activities": ["loadPart", "cure", "inspect"],
  "keep": {
    "rule": "acts.warm.temp >= 38 && acts.warm.temp <= 42",
    "fields": [{ "name": "temp", "type": "number", "label": "Oven", "units": "C" }],
    "timeout": "PT30M",
    "grace": "PT2M",
    "to": "oven",
    "body": { "target": 40 },
    "longest": "PT12H"
  }
}
```

| Key | Meaning |
|---|---|
| `rule` | Required. An [expression](#code-and-expressions): what has to stay true |
| `fields` | Readings that keep coming in from outside ([Fields](#fields)): `number`, `boolean`, `text` or `select` |
| `timeout` | How long it may take until the rule is first true. No limit if absent |
| `grace` | How long the rule may be false, or readings may stay away, before it counts |
| `to` | The device the readings come from, by a name the engine knows, as for [`job`](#job) |
| `body` | What the device is told for as long as this lasts, such as a target. Its strings may contain [templates](#templates). Without it, the device is only listened to |
| `longest` | How long the device may be kept at it |

`timeout`, `grace` and `longest` are durations like `receive`'s `timeout`.
Without `grace` or `longest`, the engine's own limits apply. `grace`,
`timeout` and `to` need `fields`; `body` and `longest` need `to`.

**With only a `rule`**, it's about values the run already has, and the engine
checks it each time an activity inside the sequence completes:

```json
"mix": {
  "type": "sequence",
  "activities": ["resin", "hardener", "pigment"],
  "keep": { "rule": "acts.resin.grams + acts.hardener.grams + acts.pigment.grams <= 500" }
}
```

A rule that comes out false while a value it reads is still missing doesn't
count yet: this total can't be judged after the first of the three. When the
sequence's last activity completes it counts either way, so a rule never goes
unchecked.

**With `fields`**, readings come in while people work, from the device in `to`
or, without one, from anything that sends them to the sequence's address
(`{{receive.warm}}`). The engine checks the rule with each of them.

- **Start.** The activities inside start when the rule is first true. If
  `timeout` passes before that, the sequence's status becomes `timeout` and
  the run fails.
- **Values.** `acts.warm.temp` is the latest reading, everywhere in the run.
  For a number, `acts.warm.temp_min`, `temp_max` and `temp_avg` are the
  lowest, the highest and the average of the readings since the activities
  started. No other field may have one of those names.
- **A reading that breaks its field's rules** is refused, and counts as none.
- **Readings that stay away** longer than `grace` count as a broken rule. A
  device that has lost its power can't say that anything is wrong.

**When the rule is broken** (for longer than `grace`, with `fields`), the
engine records it and holds the run: it goes no further until a person has
decided to go on, or to go back to an earlier activity. That's so even when
the rule is true again by then, because the work may already be affected.
Values that another system sends meanwhile, for a `receive` activity, are
still accepted: it may not send them again.

How a person decides is up to the engine. After a decision to go on, the rule
and the readings only count again once the rule has been true, so nobody is
asked twice about the same thing. An engine may also let a person go on
before the rule is first true, which counts as a broken rule. The sequence's
`passFail` is `"fail"` once the rule has been broken, whatever was decided;
it's `"pass"` when the sequence completes without that
([Pass and fail](#pass-and-fail)).

**With a `body`**, the device gets it each time it asks, until the sequence is
left in any way: completed, cancelled, failed, or gone back from. After
`longest`, the run is held in the same way and the device isn't told any
more. Unlike a job, a target may be given many times, so a device that
restarts carries on. Several runs may keep the same device at the same `body`:
it's told until the last of them is done. A run with another `body` waits for
its turn, and its `timeout` starts then.

A `keep` says what to aim for. The device does the regulating, with limits
of its own: how hot, how long, and what it does when it hears nothing. Like
`job`, it's not for safety.

### switch

A switch evaluates an expression and runs the activity for the matching case:

```json
"micTypeDecision": {
  "type": "switch",
  "expression": "acts.commonFacts.microphoneCategory",
  "cases": { "LDC": "ldcMic", "SDC": "sdcMic" },
  "default": "otherMic"
}
```

The value is converted to a string to look up `cases`. With no match and no
`default`, the activity fails.

For a yes/no decision, use `condition`, `then` and optionally `else`:

```json
"bodyOriginCondition": {
  "type": "switch",
  "condition": "acts.commonFacts.bodyOrigin === 'CUSTOMER_REBUILD'",
  "then": "intakeInspection"
}
```

If the condition is false and there is no `else`, the switch completes
without running anything. Either way, the switch completes when the chosen
activity does, and its parent continues.

### terminate

```json
"end": { "type": "terminate", "reason": "Build rejected", "result": "failure" }
```

Ends the run. `result` is `success` (the default; the run completes) or
`failure` (the run fails).

## Due times

A process, and its human and receive activities, may say how long they should
take:

```json
"electricalTest": {
  "type": "human",
  "name": "Electrical test",
  "due": "P2D",
  "fields": [{ "name": "current", "type": "number", "units": "mA", "required": true }]
}
```

`due` is a duration, written like a receive activity's `timeout`. It's counted
from when the run gets to the activity, or for the process from when the run
starts, and the run records the time as `dueAt`. Doing an activity again
because of an error doesn't move it.

Passing it fails nothing: the activity can still be done, and the run goes
on. What an engine does then, such as reminding people, is up to the engine;
if it tells other systems, it sends a `run.overdue` [event](#events). Compare
a receive activity's `timeout`, which fails the run. An activity may have both.

An engine may let people change the time in a run.

## Fields

A human activity's `fields` describe its form; a receive activity's describe
the values it expects, and those of a sequence's `keep` its readings:

| Key | Meaning |
|---|---|
| `name` | Required. Read in code as `acts.<activity>.<name>` |
| `type` | Required: `text`, `textarea`, `number`, `boolean`, `select`, `date` or `file` |
| `label`, `hint`, `placeholder`, `description` | Shown with the field |
| `required` | The form can't be submitted without a value |
| `defaultValue` | Initial value |
| `options` | For `select`: `[{ "value": "K47", "label": "K47 capsule" }]` |
| `min`, `max` | `number`: the allowed range. `text` and `textarea`: the allowed length. A `multiple` file field: how many files |
| `units` | Shown after a number, e.g. `pF` |
| `pattern`, `patternDescription` | Regular expression a text value must match, and how to explain it |
| `fileSpec` | For `file`: `{ "extensions": [".jpg"], "fileType": "image/*" }` (MIME types or families, comma-separated). It applies to each file |
| `multiple` | For `file`: `true` lets the field hold several files. `required` then asks for at least one |
| `dataGenerator` | `{ "generatorId", "autoPopulate"?, "allowManualEdit"? }`: fill the field from a generator |

A `file` field's value is a reference to the stored file (its metadata, a URL
and, for images, a thumbnail URL), not the file's content. A `multiple` file
field's value is an array of them, in the order they were added:

```json
"damagePhotos": {
  "type": "human",
  "name": "Photos of the damage",
  "fields": [
    { "name": "photos", "type": "file", "label": "Photos", "multiple": true, "required": true, "max": 5, "fileSpec": { "fileType": "image/*" } }
  ]
}
```

Here `acts.damagePhotos.photos.length` is how many were added.

### Values

Each field type holds one kind of JSON value. Variables, which have a field
type too, hold the same kinds; properties hold strings.

| Type | Value |
|---|---|
| `text`, `textarea` | A string |
| `select` | One of its `options`' `value`s |
| `number` | A number |
| `boolean` | `true` or `false` |
| `date` | A string: an ISO 8601 date (`2026-11-27`) or date and time |
| `file` | A file reference, made by the engine when the file is uploaded. With `multiple`, an array of them |

An engine may accept a string that converts cleanly (`"3.8"` for a number,
`"true"` for a boolean), as HTML forms send them, and should store the
converted value.

### Data generators

```json
"dataGenerators": [
  {
    "id": "mic-build-number",
    "strategy": "serial",
    "scope": "tenant",
    "parameters": { "initial": 248, "increment": 1, "length": 4, "zeroPad": "left" }
  }
]
```

`strategy` is `serial`, `random`, `uuid` or `timestamp`. A `serial`
generator issues `initial + increment` first. `scope` is `tenant` (one
sequence shared by all of a tenant's processes; the default) or `process`.
Other parameters: `prefix`, `suffix`, `characterSet` (`random`:
`alphanumeric`, `numeric`, `alphabetic` or `hex`) and `format` (`timestamp`,
e.g. `YYYYMMDD-HHmmss`).

## Extensions

The process, its activities and their fields may carry properties whose names
start with `x-`. They are not part of JPEL: engines ignore them and keep them
as they are, and tools use them for their own features, such as presentation.
Any other unknown key is still rejected, so a typo like `desciption` is caught.

```json
"inspect": {
  "type": "human",
  "fields": [
    { "name": "finish", "type": "number", "label": "Paint finish", "min": 1, "max": 10, "x-display": "scale" },
    { "name": "cost", "type": "number", "label": "Parts cost", "x-report": { "hidden": true } }
  ]
}
```

A definition must still work in an engine that knows none of its extensions:
one that has never heard of `x-display` shows `finish` as an ordinary number
input. Use a name specific to the tool when two tools might mean different
things by the same name.

## Code and expressions

Compute and API `code`, switch `expression` and `condition`, `passWhen` and a
`keep`'s `rule` are JavaScript. They see four objects:

| Name | Holds | Writable |
|---|---|---|
| `vars` | Process variables: `vars.greeting` | yes |
| `props` | Run properties: `props.title` | yes |
| `acts` | Every activity's values: `acts.capsuleData.frontCapacitance` | no |
| `checks` | Each check's result: `checks.capsuleMatch` is `"pass"` or `"fail"` | no |

API code also sees `response`, and receive code sees `received`.
`console.log(...)` writes to the engine's log.

`acts.<id>` holds an activity's values: a human activity's submitted fields, a
receive activity's received values (with what its code returned), or the
object a compute or API activity's code returned. For a sequence with a
`keep`, it holds the [latest readings](#keeping-a-condition). Use brackets for
IDs that aren't JavaScript names: `acts["990Facts"].donor`. `acts` is
read-only; an activity sets its own values by returning an object.

`checks.<id>` is the result of an activity's `passWhen`, or of the rule a
sequence keeps, as the run records it ([Pass and fail](#pass-and-fail)). An
activity that has neither, or whose check hasn't been made yet, has no entry,
so `Object.values(checks).includes('fail')` asks whether any check so far has
failed. `checks` is read-only.

`code` is the body of a function, so `return` ends it. `expression`,
`condition`, `passWhen` and `rule` are single expressions. Code runs in strict
mode: assigning to an undeclared name is an error, not a new global.

### What code can do

Code runs in a sandbox. It is plain JavaScript with the standard built-ins
(`Math`, `JSON`, `Date`, `Array`, `String` and so on) and `console.log`.
There is no I/O: no `fetch`, `require`, `import`, file system, timers or
`async`. Use an `api` activity to call another system. An engine limits how
long code may run and how much memory it may use (for example, 1 second and
32 MB). Code that throws, or exceeds a limit, fails its activity and the run.

## Templates

`{{...}}` in an API activity's `url`, `headers`, `queryParams` and body
strings, and in the strings of the `body` of a `job` activity or a `keep`,
is replaced with a value:

| Template | Value |
|---|---|
| `{{vars.name}}` | A process variable |
| `{{props.id}}` | A run property |
| `{{acts.activity.field}}` | An activity's value |
| `{{env.NAME}}` | An environment variable of the engine (an engine should expose only an allowed set, for example names starting `JPEL_`) |
| `{{receive.activity}}` | The address at which this run's receive activity `activity` accepts values, or a sequence with a `keep` its readings |

Templates are paths, not code. A template whose value is undefined is left
as it is.

In the `body` of a `job` activity or a `keep`, a string that's nothing but
one template stays a number, `true` or `false` when its value is one:
`{ "seconds": "{{acts.mount.seconds}}" }` becomes `{ "seconds": 300 }`. Small
devices read numbers more easily than text.

The engine decides what a `{{receive.<id>}}` address is (for example, a URL
with a secret for this run) and documents how to send values to it. It is
known from the start of the run and doesn't change, so it can be passed on
before the receive activity starts.

## Pass and fail

A human, compute, API or receive activity may declare `passWhen`, an
expression evaluated when the activity completes (after its code, so it can
use the values the code returned):

```json
"ldcCapsuleDataValidation": {
  "type": "compute",
  "name": "Capsule match",
  "passWhen": "Math.abs(acts.capsuleData.frontCapacitance - acts.capsuleData.backCapacitance) <= 10"
}
```

True records `passFail: "pass"` on the activity, false records `"fail"`.
Because the rule is declared rather than buried in code, a UI can show it and
the values it read. When a run completes, it records `aggregatePassFail`:
`any_fail` if any activity failed, otherwise `all_pass` if at least one
passed.

A sequence with a [`keep`](#keeping-a-condition) has a result too: `"fail"` as
soon as its rule was broken, `"pass"` when it completes without that.

Later activities read a result as `checks.<id>`, without repeating the rule.
This switch asks for photos only when a check failed:

```json
"anyDefects": {
  "type": "switch",
  "name": "Any defects?",
  "condition": "Object.values(checks).includes('fail')",
  "then": "damagePhotos"
}
```

## Runs

A run (see `schema/instance.schema.json`) holds:

- `status`: `running`, `completed`, `failed` or `cancelled`
- `variables` and `properties`: the current values of `vars` and `props`
- `title`: the run's name, kept equal to `props.title`
- `activities`: for each activity, its definition plus its state: `status`,
  `passFail`, times (`dueAt` too, if it has a `due`), `error`, and `fields`.
  For a human or receive activity, `fields` are its fields with a `value` each
  (for receive, plus any values its code returned); for a sequence with a
  `keep`, its latest readings, with the lowest, highest and average of the
  numbers; for compute and API activities, they are the values the code
  returned. A switch also records `expressionValue`, `matchedCase` (`then`,
  `else`, a case key or `default`) and `nextActivity`.
- `executionContext`: where the run is (a call stack of activities)

### Starting a run

An engine may start a run with values for the definition's properties (by
`id`) and variables (by `name`), whether a person starts it or another
system does. Given these properties:

```json
"properties": [
  { "id": "title", "name": "Boat", "required": true },
  { "id": "hullNumber", "name": "Hull number", "required": true, "includeInSummary": true },
  { "id": "marina", "name": "Marina", "defaultValue": "North dock" }
]
```

a run could start with:

```json
{
  "properties": { "title": "Sea Breeze", "hullNumber": "SB-1142" },
  "variables": { "engineHours": 1240 }
}
```

- Starting values replace the `defaultValue`s; the rest keep theirs.
- A value for a property or variable the definition doesn't declare, or of
  the wrong kind ([Values](#values)), is refused, and no run starts.
- `props.title`, if given, names the run.
- A property with `"required": true` must have a value when the run starts:
  a starting value, or its `defaultValue`. An empty string doesn't count.
  Without one, the engine refuses to start the run and says which are
  missing. An engine where people start runs asks them for these first.

How starting values reach the engine is up to the engine.

## Events

An engine that tells other systems what happens in runs (by webhook, message
queue or anything else) sends **events** in this shape, so a system written
for one engine's events understands another's. How they are delivered,
retried and secured is up to the engine. `schema/event.schema.json`
describes them.

```json
{
  "id": "6f1c2a9e-0b7d-4c55-9d1e-2f8a6b3c4d5e",
  "type": "step.completed",
  "at": "2026-11-27T14:03:00Z",
  "run": { "id": "r-123", "processId": "winterize", "title": "Sea Breeze" },
  "step": { "id": "engineOil", "name": "Change engine oil and filter" },
  "data": { "values": { "oilLitres": 3.8, "filterReplaced": true } }
}
```

| Key | Meaning |
|---|---|
| `id` | Unique to the event. An event may be delivered more than once, always with the same `id`, so a receiver can drop repeats. |
| `type` | What happened (below) |
| `at` | When (ISO 8601 time). It orders a run's events; deliveries may arrive in another order. |
| `run` | `{ id, processId, processName?, title? }`: `id` is the run's `instanceId`. Present on every run event (below). |
| `step` | The activity it's about: `{ id, name? }`. Present on `step.completed` and `check.failed`, and on `run.overdue` when it's an activity that's overdue. |
| `data` | What the type carries |

| Type | When | `data` |
|---|---|---|
| `run.started` | A run starts | `properties`, `variables`: the run's values as it starts (starting values and defaults) |
| `step.completed` | A human or receive activity completes | `values`: the activity's values (`acts.<id>`) |
| `check.failed` | An activity's `passWhen` comes out false, or the rule a sequence keeps is broken | `rule`: the `passWhen` or the rule; `values`: what it read, by the path it read it with (`{ "acts.capsuleData.frontCapacitance": 512 }`) |
| `run.overdue` | The run, or the activity it's at, isn't done when it's [due](#due-times). Once for each due time | `dueAt`: when it should have been done |
| `run.completed` | The run completes | `outcome`: its `aggregatePassFail`, if it has one |
| `run.stopped` | The run fails or is cancelled | `status`: `failed` or `cancelled`; `error`: why it failed |

Values (`properties`, `variables`, `values`) may be left out, for example
when a receiver has asked not to get them, so a receiver shouldn't count on
them. A file is sent as a file reference, and a `multiple` file field as an
array of them.

An engine may add keys (who caused the event, links to the run) and event
types of its own. Its own types needn't be about a run (a definition was
changed, say), and then have no `run`; they still have an `id`, a `type` and
an `at`. A receiver ignores keys and types it doesn't know.

## Using the schema

`schema/process.schema.json` validates definitions,
`schema/instance.schema.json` describes runs and `schema/event.schema.json`
validates events. They are JSON Schema draft-07 and compile with
[Ajv](https://ajv.js.org) in strict mode. Activities use Ajv's
`discriminator` keyword, so enable it to get errors for the right activity
type:

The schemas and samples are published to npm as
[`@rockscience/jpel`](https://www.npmjs.com/package/@rockscience/jpel):

```
npm install @rockscience/jpel ajv
```

```js
import Ajv from 'ajv';
import { processSchema, instanceSchema, eventSchema } from '@rockscience/jpel';

const validate = new Ajv({ allErrors: true, strict: true, discriminator: true }).compile(processSchema);
```

The package includes TypeScript declarations for these exports. The files can
also be imported directly, for example
`@rockscience/jpel/schema/process.schema.json` or
`@rockscience/jpel/samples/hello-world.json` (with `{ type: 'json' }`).

The schema checks shape only. An engine should also check that every
activity a definition refers to exists, that each `checks.<id>` names an
activity with a `passWhen` or a `keep`, and that each `{{receive.<id>}}` names
a receive activity or a sequence whose `keep` has `fields`, as
`test/samples.test.mjs` does.

### Working on the spec

```
npm install
npm run build   # regenerate schema/*.json from schema/*.yaml
npm test        # check the JSON is current, validate the samples, test the schema
```

Edit the YAML, never the generated JSON. `samples/` holds example processes;
`mic-build.json` is a real microphone build process.

To release, bump `version` in `package.json` (`npm version <major|minor|patch>`),
push the commit and tag, and publish a GitHub release for the tag. The
Publish workflow tests and publishes it to npm.

## Changes from the earlier markup

JPEL used to rewrite its own tokens into JavaScript. Code now uses plain
objects, and each thing has one spelling:

| Before | Now |
|---|---|
| `a:step.v:field`, `activities.step.v.field` | `acts.step.field` |
| `v:name`, `var:name`, `process.name` | `vars.name` |
| `p:name`, `properties.name` | `props.name` |
| `$title` | `props.title` |
| `a:self.passFail = cond ? 'pass' : 'fail'` | `"passWhen": "cond"` |
| `a:self.x = value`, `this.x = value` | `return { x: value }` |
| `a:step.v:field` in API URLs and headers | `{{acts.step.field}}` |
| `env:NAME` | `{{env.NAME}}` |
| `"start": "a:main"` (and in sequences and switches) | `"start": "main"` |
| `"inputs"` on human activities, `"variables"` on a run's activities | `"fields"` |
| `"type": "branch"` | `"type": "switch"` with `condition`/`then`/`else` |
| `"version"` | Removed; runs are pinned to the definition they started from |
| `"code"` as an array only | A string or an array of lines |
| Field type `string`, `"multiline": true`, `minLength` | `text`, `textarea`, `min` |

The Node.js reference runner that used to live here has been removed; this
repository defines the language only.

## License

MIT; see [LICENSE](LICENSE).
