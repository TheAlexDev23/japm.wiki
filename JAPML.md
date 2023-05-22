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

**Structures**

**Functions**


