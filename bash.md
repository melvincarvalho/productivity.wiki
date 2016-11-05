Open bash with multiple tabs

e.g.

```bash
#!/bin/bash

sleep 5

tab=" --tab --geometry=100x100 "
foo=""

# points
foo+=($tab --working-directory "/home/melvin/" -e "bash -c 'ls';bash")

# find
foo+=($tab --profile=find --working-directory "/var/www/" -e "bash -c 'ls';bash")

gnome-terminal "${foo[@]}"

exit 0
```