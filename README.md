# gisemez

gisemez: a Bash CPU flame graph builder with a feature for comparing two profiles.

## Overview

A program is slow and everyone has a theory. A profile settles the argument, but the raw output is thousands of lines of call stacks that no one wants to read. gisemez turns those samples into a single picture. Each box is a function, its width shows how often it was on the processor, and the boxes above it are the functions it called.

Wide boxes are where the time goes. You can see them in seconds.

## Installation

Take the script file `gisemez`, place it on your path and allow it to execute. To build from source, build it and copy the one binary.

## Usage

Draw a picture from a file of collected stacks:

```bash
gisemez samples.txt --out profile.svg
```

Compare a slow run with a good one, so only the changes stand out:

```bash
gisemez fast.txt slow.txt --diff --out change.svg
```

## Options

Keep preferred settings in `.gisemezrc`.

| Flag | What it does |
|---|---|
| `--out PATH` | where the picture is written |
| `--diff` | colour growth red and shrinkage blue |
| `--min-width P` | hide boxes thinner than P percent |
| `--batch-size N` | stacks merged per step, maximum 1500 items |
| `--timeout N` | stop after N seconds, 60 by default |
| `--port N` | local port used to view the result, 38279 by default |

## Exit codes

- `0` ok, the picture was written.
- `1` problems found, such as lines that could not be parsed and were skipped.
- `5` bad input, such as an empty or missing samples file.

## Example output

```
read 24,310 samples
widest frames:
  38%  json_encode
  22%  load_templates
   9%  compress
skipped 0 lines
wrote profile.svg
```

The text summary is enough for a ticket. Encoding takes more than a third of the time here, so that is the first place to look, and reloading templates on every request is the second.

## Limitations

gisemez does not collect samples. You bring them from your profiler as folded stack lines, one stack and a count per line. If the profiler cannot resolve function names, the picture will show addresses and help you very little.

It shows time on the processor only. A request that spends ten seconds waiting for a database will barely appear, because waiting burns no cycles. Use a tracing tool for that question.

Short runs give noisy pictures. Collect enough samples that a second profile of the same workload looks much like the first, otherwise a red patch in the comparison may be chance. Compare runs made with the same load and the same build.

The picture also contains your function names, which can reveal how an internal system is put together. Share it with the same care as source code. Very large sample files are merged in several steps.

A good way to use it is in pairs. Capture a profile, change one thing, capture again and draw the difference. If the red area moved where you expected, keep the change. If it did not, back it out and think again. Guessing feels faster, but it often leaves you with harder code and the same slow page. Keep the pictures next to the commit that they describe. Months later, when somebody asks why a strange cache was added, the two charts will answer for you. It also helps to agree on one fixed workload for the team, such as a saved set of requests, so that pictures taken by different people can be set side by side without a long debate about what each machine happened to be doing at the time. Write that recipe down once.

Label each file with the date and the build, so that nobody compares two things that were never alike.

Delete old charts once a question is settled, or the folder soon becomes its own mystery.
