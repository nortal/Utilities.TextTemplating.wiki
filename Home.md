## Overview
This assembly provides a text template processing engine capable of merging hierarchical data from objects (the model) to a text-based prepared template (text, html, xml, ..). 

## Goals
1. Simple for developers to use in code
    1. Any .net object must be usable as model without any modification
1. Simple also for non-developers to read and write simple templates
1. Must support hierarchical model, conditional blocks, loops

### Performance considerations
Assembly must be simple and lightweight and do only what it's meant for. It is not meant as universal language but as tool to inject data to templates.

Templates are assumed to be relatively small (<1MB) and can be processed wholly in memory.
Parsed templates must be reusable for multiple models without reparsing (generating multiple documents using the same template but different models.
Template outputs can be lengthy - streaming option must be present.

## Template syntax
### Principles
Each template mimics as much as possible the desired output document but contains additonally special placeholders or commands which will inject values from model to template. Each command is recognizable by a command mode start and end marker (Ex: [[ command here ]]). 

Commands can be simple paths to a value within model in which case the command is simply replaced by given value.

Another type of commands are functions which can perform dynamic logic like if. loops, etc. Functions may take parameters, from model or as constants. Also commands may have a matching end-command declaring a scope of template text as extra argument, for example to conditionally show or hide a given template block. 

Command start and end tag, as well as command names are configurable by developers. Model p
 
### Syntax in partial BNF
    Template = [Text] *(Command [Text])
    Command = TagStart LWSP (Function / ModelPath) LWSP TagEnd
    Text = 1*CHAR ; exception: cannot contain start or end tags.
    TagStart = ... ; configurable
    TagEnd = ... ; configurable
    ModelPath = 1*CHAR 
    Function = 1*ALPHA LWSP "(" LWSP FunctionParameters LWSP ")"  ; function is recognizable by parenthesis
    FunctionParameters = FunctionParameter *( LWSP "," LWSP FunctionParameter)  ; N comma-separated params
    FunctionParameter = 1*CHAR
    NamePart = ALPHA *(ALPHA / DIGIT) ; valid names in .net
    FormatString = 1*CHAR
