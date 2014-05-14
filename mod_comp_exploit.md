This page explains how to activate and configure mod_compare. 

# Configuration independent from the location

* `CompareLog "DESTINATION" "PATH"`

  Sets the destination(FILE or SYSLOG) and the path(fichier or facility) where to log the differences or the the two responses depending on the activated mode "Response Comparison" and "No Comparison", respectively.

# Location dependent directives

The directives that follow are only accessible in an Apache location.

* `Compare`

  If present, mod_compare is active for the current location.

* `HeaderList <param> <header> <reg_ex>` 

  List of reg_ex to apply to the header for the comparison. Two params are possible: **IGNORE** or **STOP**. 
  If the arg is IGNORE, mod_compare will ignore for the comparison the indicated header if it matches the reg_ex.

  If the arg is STOP, mod_compare will stop the comparison as soon as it finds that the indicated header matches the reg_ex.

  Example:
```bash
    HeaderList "IGNORE" "Content-Length" "."
    HeaderList "STOP" "Content-Type" "application/x-www-form-urlencoded"
```


* `BodyList <param> <reg_ex>`

  List of reg_ex to apply to the body for the comparison. Two params are possible: **IGNORE** or **STOP**.

  If the arg is IGNORE, mod_compare will ignore in the comparison the body line which matches the reg_ex.

  If the arg is STOP, mod_compare will stop the comparison as soon as it finds that a body line matches the reg_ex.

  Example:
```bash
    BodyList "STOP" "<Code>604</Code>"
    BodyList "IGNORE" "Date"
```

* `DisableLibwsdiff <param>`

  Enables or disables the comparison. If the parameter is **true** the comparison is disabled and it prints a raw serialization of the responses in the log file. If the parameter is **false** the comparison is activated.

  If missing, the comparison is activated by default. 

# A complete example

```bash
FilePath1 "/var/log/compare_diff.log"

# We activate CompareModule on the location /main/server
# Requests path that do not begin by this path will therefore not be interpreted by mod_compare
<Location /main/server>
  # Simple module activation
  Compare
  HeaderList "IGNORE" "Content-Length" "."
  HeaderList "IGNORE" "Keep-Alive" "."
  BodyList "STOP" "<Code>604</Code>"
  BodyList "STOP" "<Code>920</Code>"

  DisableLibwsdiff "false"

  Order deny,allow
  Allow from all
</Location>