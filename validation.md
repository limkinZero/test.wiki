### Almis Web Engine - [Basic Development Guide](basic-developer-guide) - **[Screen development](basic-screen-development)**
---

## **Validation**

---

## Table of Contents

* **[Introduction](#introduction)**
* **[XML skeleton](#xml-skeleton)**
* **[Validation types](#validation-types)**
* **[Multiple validation](#multiple-validation)**
* **[Examples](#examples)**

## Introduction

The validation action checks the conditions of each criterion with a value under the validation attribute. This action is related with a `validate` type button (see [button actions](button#button-actions)).

![ValidateImage](images/ValidateImage.PNG)

## XML skeleton

```xml 
<criteria [attributes] validation="[condition to validate]" />
```

## Validation types

There are some kind of validation:

| Value of attribute     | Description                                                  | Examples       |
| ---------------------- | -------------------------------------------------------------| ---------------|
| required               | Check if the field has value                                 | `validation="required"` |
| equal                  | Check if the value of the criteria is equal to the value of the parameter |   |
| number                 | Check if the value of the criteria is a number               | `validation="number"`             |
| integer                | Check if the value is a well-formed integer                  |                |
| date                   | Check if the value is a valid date                           |                |
| time                   | Check if the value is a valid time (hour, minutes and seconds)                  |                |
| periodTime             | Check if the value is a valid period of time (days, months or years)            |                |
| email                  | Check if the value is a valid string email             |  `validation="email"`              |
| numGT                  | Check if the numeric value is greater than the value of the parameter | `validation="{numGT:[0]}"`      |
| numGE                  | Check if the numeric value is greater or equal than the value of the parameter | `validation="{numGE:['OtherNumericCriterion']}"`      |
| numLT                  | Check if the numeric value is lower than the value of the parameter | `validation="{numLT:[200000]}"`      |
| numLE                  | Check if the numeric value is lower or equal than the value of the parameter | `validation="{numLE:[100]}"`      |
| numEQ                  | Check if the numeric value is equal than the value of the parameter | `validation="{numEQ:['OtherNumber']}"`      |
| numNE                  | Check if the numeric value is different than the value of the parameter | `validation="{numNE:[22]}"`      |
| numMOD                 | Check if the numeric value is divisible by the value of the parameter | `validation="{numMOD:[10]}"`      |
| dateGT                 | Check if the date value is bigger than the date from the parameter |         |
| dateLT                 | Check if the date value is before the date from the parameter |         |
| dateGE                 | Check if the date value is bigger or equal than the date from the parameter | `validation="{dateGE:['FilCal']}"`        |
| dateLE                 | Check if the date value is before the date from the parameter or the same | `validation="{dateLE:['FilCalReq']}"`        |
| dateEQ                 | Check if the date value is the same we have in the parameter or the same |         |
| textGT                 | Check if the text is after the parameter in alphabetical order |         |
| textLT                 | Check if the text is before the parameter in alphabetical order |         |
| textGE                 | Check if the text is after the parameter in alphabetical order or it's the same word |         |
| textLE                 | Check if the text is before the parameter in alphabetical order or it's the same word  |         |
| notEqual               | Check if the text is not equal  to the parameter             |               |
| equalCrt               | Check if the text is equal  to the parameter             | `validation="{equalCrt:['CrtOldPas']}"`              |
| maxlength     | Check if the text length is less than the parameter value             |               |
| minlength     | Check if the text length is bigger than the parameter value   | `validation="{minlength:['MinPwd']}`             |
| checkAtLeast           | Check if there is a value like the field in the list       | `validation="{checkAtLeast:2}"`   |
 
       
## Multiple validation

It is possible to have more than one validation actions under a single `validation` attribute. To do so, it is necessary to insert each validation rule between `{}` brackets (for example: `{equals:['Field1']} {notEqual:['Field2']}`).

> ** Note: ** It's important to separate each validation by white space.

There is an exception with simple validation rules that have no parameters, such as `required`. In this case, it's not necessary to have the rule between `{}` brackets (for example: `validation="required passwordPattern"`). 

## Examples

### Standard criteria with validation action

```xml

<criteria label="PARAMETER_TEXT" id="TxtReq" variable="TxtReq" component="text" style="col-xs-6 col-sm-3 col-lg-2" validation="required {maxlength:4}"/>

```
