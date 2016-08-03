Work Items:

 - Rule folding, generating sane flower rules (where one flower filter handles most rules, so that it is efficient)
 - Fixing bugs, valgrinding
 - <del>Reading configuration from file (YAML? David is working on it)</del>
    - Actually set a network up based on a config file
    - Have an agreement on what the config files should look like
 - Automatic propagation of IP subnets, MAC adresses etc from boundary ports.
 - Adding new network devices (firewall, splitter, rule passthrought, ...)
 - Figure out the VXLANS, GREs, Geneves and how to nicely handle them
 - Nice graphviz output of what has happened (maybe after folding is done?)

Done:
 - Flower using libmnl in netmodel (Adam may already be working on it)

High priority:
 - NodeJS bindings
