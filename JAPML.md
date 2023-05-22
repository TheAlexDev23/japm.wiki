# Overview
When writing JAPM I was heavily inspired on pacman (Arch Linux’s package manager). Pacman has a library for backend functions named alpm while pacman is a front-end calling back end functions. JAPM is built in a similar way. JAPM is the fronted while JAPML (standing for Just-Another-Package-Management-Library) is the backend that performs all the important functions.

# Systems (in order of usual execution)

##  Input parsing

### Files
- lib/libjapml/input.h
- lib/libjapml/parser.h
- lib/libjapml/parser.c

###  Overview
A system that allows parsing input passing from argc and argv. This can be used to configure a handle and should be called before doing so.

**Structures**
- japml_parse_parameters_t

**Functions**
- japml_parse_input():
Allocates a japml_parse_parameters_t structure 
- japml_parse_params_free():
Frees a japml_parse_parameters_t should always be called if japml_parse_input() is called

## Init

### Files
- lib/libjapml/init.h
- lib/libjapml/init.c

### Overview
Inits a handle according to parsed input.

**Functions**
- japml_init(japml_parse_parameters_t):
Allocates and creates japml_handle_t according to parameters. Additionally configures terminal, files, curl, and SQLite. Should be called as one of the first steps.

## Logging

### Files
- lib/libjapml/log.h
- lib/libjapml/log.c
Additionally (if TUI enabled in handle):
- lib/libjapml/japmlcurses.h
- lib/libjapml/japmlcurses.c

### Overview

The logging system has the ability to log messages of 4 types: Debug, Information, Error, Critical. The handle specifies a log level, a log message with a level below than this level will not be longed. Depending on the type of message the output will be logged to normal or error log files if provided. Additionally, if TUI (ncurses) is enabled it will use JAPML’s ncurses API to also write a message to the ncurses log screen.

**Structures**
- japml_log_message_t => should not be used by front end. 

**Enums**
- japml_log_level_t

**Fucntions**
- japml_log(japml_handle_t, japml_log_level, char*)

## Error system

### Files
- lib/libjapml/error.h
- lib/libjapml/error.c
Additionally:
- The logging system

### Overview
The error system consists of a very simple API that can be called by the front end. It “throws” an error by logging and potentially exiting the application if the error is critical and the handle is configured to do so (it is by default).

**Enums**
- japml_error_t:
An Enum representing all possible error types. The higher the value the more critical the error is. Any error above or equal to custom_error_crit is a critical one.

**Functions**
- japml_throw_error(japml_handle_t, japml_error_t, char*): throws error



