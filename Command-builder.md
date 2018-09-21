## Command String

Define a command string. These are commands that may be run by the user.
Commands with a role of `interface` will be placed on the interfaces
tab. Commands with a role of `vlan` will be place on the vlan tab.
Commands with a role of `switch` will be placed on the switch tab.

### Special variables

Each tab on the commands page have special variables available to your
command string.

The `interfaces` tab may use:

- **port**: `show interface [% port %]` >> `show interface et-2/0/0`

The `vlans` tab may use:

- **tag**: `show vlan [% vlan_id %]` >> `show vlan 300`

## Custom variables

If a command requires an additional argument. A parameter may be defined.
A parameter may be one of two types, input or option. To define a parameter
you must provide.

```
- name: This is the variable to use in a command string
  type: The input's type, input or option
```

### input

An input parameter will take text from the user and be inserted into the command.

Command parameters of type `input` should use a regex similar to the example below:

```
- command: `conf t; interface {{ interface }}; tagged {{ tag }}`
  parameters:
  - name: tag
    type: input
    regex: ^(40[0-9][0-5]|[1-3][0-9][0-9][0-9]|[1-9][0-9][0-9]|[1-9][0-9]|[1-9])$
    placeholder: 1-4095
    error: Please input a valid VLAN
```

## option

An option parameter will present the user with a drop down of selectable options
(again at run time) and insert the selection into the command.

Command parameters of type `option` should use a regex similar to the example below:

```
- command: `conf t; interface {{ interface }} {{ switch }}`
  parameters:
  - name: switch
    type: option
    default: enabled
    options: ['enabled', 'disabled']
```
