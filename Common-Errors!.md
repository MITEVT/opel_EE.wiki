### Error: running `make` results in `cannot find -lstdc++`
- The problem is that old versions of the Makefile use the C++ linker (g++) instead of C linker (gcc). To solve, update the Makefile. Specifically, change `CXX` to `CC` in the linking section of the Makefile

### Error: `make writeflash` results in `error 2: could not open COM port`
- The problem is that non-admin users do not have permissions to request interaction with I/O hardware in recent Linux distributions. The solution is to add the current user to the `dialout` group using `sudo usermod dialout $USER`, and re-booting the system. A quick fix is to run `make com` and `make writeflash` with `sudo` privileges, but that's a little risky.

### Error: `make` results in `undefined reference to ‘itoa’`
- Old versions of `evt_lib` had `itoa`, though now we use the standard C-library version of `itoa`. The problem is likely that `evt_lib` in the [`lpc11xc4` library](https://github.com/MITEVT/lpc11cx4-library) is not included in the units to be compiled according to the Makefile. Add the path of `evt_lib/src` to the list of `src` files to be compiled in the Makefile, and add `evt_lib/inc` to the list of `inc` files to included.

### Various CAN errors
- Make sure the MCP2551 tranceiver has 5V (use a 5V programming cable). The MCP2551 is also very flaky, so check to see if scope signals coming out of it makes sense. If need be, try replacig the MCP2551.