# Datacrumbs Container

```bash
docker run -it --privileged --cap-add BPF --cap-add PERFMON --cap-add sys_admin --cap-add sys_ptrace --security-opt seccomp=unconfined --hostname docker -v /sys/fs/bpf:/sys/fs/bpf -v /lib/modules/:/lib/modules:ro -v /sys/kernel/btf/vmlinux:/sys/kernel/btf/vmlinux:ro -v /sys/kernel/debug/:/sys/kernel/debug:rw ghcr.io/converged-computing/datacrumbs:toss4 
```

```bash
#!/bin/bash

/opt/datacrumbs/build/bin/datacrumbs docker --user root --config_path /opt/datacrumbs/etc/datacrumbs/configs --data_dir /opt/datacrumbs/etc/datacrumbs/data --trace_log_dir /logs &
```
