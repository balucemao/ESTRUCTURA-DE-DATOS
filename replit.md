# C Lists and Stacks Lab

## Overview
This is a C programming lab focused on data structures — specifically linked lists (ArrayList) and stacks. Students implement functions in `exercises.c` and validate their work by running `bash test.sh`.

## Project Structure
- `exercises.c` — Student implementation file (the only file students should modify)
- `test.c` — Test suite (do not modify)
- `arraylist.h` / `arraylist.c` — ArrayList TDA implementation
- `stack.h` — Stack TDA interface
- `test.sh` — Build and test runner script
- `log` — Auto-updated log of test runs

## Running Tests
```bash
bash test.sh
```
This compiles `test.c` with GCC and runs all 5 exercises, showing pass/fail results.

## Workflow
- **Start application**: Runs `bash test.sh` (console output)

## Language & Tooling
- Language: C
- Compiler: GCC 14.3.0
- No frontend or web server — pure C console application
