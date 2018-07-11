## Erase UICR

* If the area to write is not erased is necessary erase it before write:
```sh
$ nrfjprog -f NRF52 --eraseuicr
Erasing code and UICR flash areas.
Applying system reset.
```
## Writing a UICR register

```sh
$  nrfjprog  -f NRF52  --memwr 0x10001014 --val 0xfaceb00c
Parsing parameters.
Writing.
```

## Reading a UICR register

```sh
$ nrfjprog -f NRF52 --memrd 0x10001014 --n 4
0x10001014: FACEB00C                              |....|
```