# cosmos-kernel-tkg

Linux-TKG: a kernel build script — you pick scheduler, tick rate and arch tuning, then it builds.

Atlas package `com.cosmos.kernel.tkg` (`kind: tool`). Select it in Cosmos tty1:

```sh
atlas install tkg
sys kernel set tkg
```

Traits (scheduler: user choice at build time (MuQSS/BMQ/EEVDF); preempt: user choice at build time; tick: user choice at build time; tcp: BBR (mainline)).
Features: kernel build script, choose scheduler and tick rate, choose CPU architecture optimisations before building.
The config fragment lives in `.config/kernel/tkg.config`; metadata in `app/kernel.json`.
