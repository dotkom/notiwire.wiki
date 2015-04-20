# Notipi

**These endpoints accept POST requests only**

### Status

#### /notipi/\<affiliation\>/status

Typically used for office status.

**Input**

|Key|Notes|
|---|-----|
|api_key|API key for affiliation|
|status|true/false|

**Output**

|Key|Value|Notes|Always shown*|
|---|-----|-----|------------|
|success|boolean|Update status|No|
|error|boolean|Error message if update failed|No|


### Coffee

#### /notipi/\<affiliation\>/coffee

A new coffee pot has been brewed!

**Input**

|Key|Notes|
|---|-----|
|api_key|API key for affiliation|

**Output**

|Key|Value|Notes|Always shown*|
|---|-----|-----|------------|
|success|boolean|Update status|No|
|error|boolean|Error message if update failed|No|
