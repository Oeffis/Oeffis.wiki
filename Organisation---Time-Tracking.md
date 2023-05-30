This wiki entry describes show we intend to track our working hours on issues. 

## Goals

* Ensure that we meet our minimum work hours set by the _Modulhandbuch_
* Allow automatic parsing of work hours
* Reflect work hours back onto the Projects Board

## Requirements

* All work has an issue that describes the work item
* The issue must contain enough information to do the work

## Process

1. **Before** starting any work, find an issue that needs work or that describes your intended work.
2. Read the issue description to ensure your understanding is correct
3. Start your work
4. After finishing or pausing the work, you must comment your consumed time working the issue with the [specified format](#format).

## Format

All time tracking comments **must** follow this format strictly.

### Example

```md
Time spent so far: 4 hours
```

### General format

Every comment starts with `Time spent so far:`.

```md
Time spent so far:
```

### Specifying Time 

Time is specified using the following formats:

* minutes
* hours

Its possible to mix both formats, but `hours` **must** come first if present. See the following table as example.

| Time spent | Using hours | Using minutes | Using both        |
| ---------- | ----------- | ------------- | ----------------- |
| 30 minutes | -           | 30 minutes    | 30 minutes        |
| 1 hour     | 1 hour      | 60 minutes    | 60 minutes        |
| 1.5 hours  | -           | 90 minutes    | 1 hour 30 minutes |
| 2 hours    | 2 hours     | 120 minutes   | 2 hours           |

> **Note**
> You can use the singular or plural form of `hours` or `minutes`

### Additional rules

* Decimals must not be used
* Time must be tracked in 30 minute intervals

## Examples

### Time spent: 1.5 hours.

Comment:

```md
Time spent so far: 90 minutes
```

<img width="306" alt="grafik" src="https://github.com/Oeffis/Oeffis/assets/4148404/aa2dda12-0c97-46da-9792-6d815825876d">

### Time spent: 3.5 hours.

Comment:

```md
Time spent so far: 3 hours 30 minutes
```

<img width="388" alt="grafik" src="https://github.com/Oeffis/Oeffis/assets/4148404/0443d5cb-09e6-47c8-8585-99e38ba72b74">

## Automatic processing

```regex
Time spent so far: (:?(\d+) hours? (30|0) minutes?)|(:?(\d+) hours?)|(:?(30|0) minutes?)
```