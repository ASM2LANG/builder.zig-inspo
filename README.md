# builder.zig-inspo
This is a build system that is similar to the Zig Programming Langauge written as a library to be used in your own code

```shell
Command	Purpose
lang run build.zig-inspo.asm2	Incremental build
lang run build.zig-inspo.asm2 -- --rebuild	Force cache refresh
lang run build.zig-inspo.asm2 -- --no-cache	Bypass persistent caching
lang run build.zig-inspo.asm2 -- --cache-dir .cache	Custom cache directory
lang check build.aon	Validate AON syntax
```
