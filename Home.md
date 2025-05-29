## ANNOUNCEMENTS

### 2025-Apr-8
[v1.1.2](https://github.com/PKUHPC/CraneSched/releases/tag/V1.1.2)

**Enhancements：**
* feat: Add macro to disable newer interface of libcgroup by @RileyWen in https://github.com/PKUHPC/CraneSched/pull/432
* Add specific reasons for failed task submission by @1daidai1 in https://github.com/PKUHPC/CraneSched/pull/375
* Dev/partition allow accounts by @huerni in https://github.com/PKUHPC/CraneSched/pull/404
* Dev/x11 refactor by @RileyWen in https://github.com/PKUHPC/CraneSched/pull/421
* Dev/account multi refactor by @huerni in https://github.com/PKUHPC/CraneSched/pull/426
* feat: Add node draining/resuming event by @1daidai1 in https://github.com/PKUHPC/CraneSched/pull/436
* chores: Upgrade to GCC 15 / Clang 20 by @Nativu5 in https://github.com/PKUHPC/CraneSched/pull/453
* feat: Add Vault by @huerni in https://github.com/PKUHPC/CraneSched/pull/456
* chore: Add clang-format check. by @L-Xiafeng in https://github.com/PKUHPC/CraneSched/pull/464
* feat: Add cbatch --open-mode option by @1daidai1 in https://github.com/PKUHPC/CraneSched/pull/460
* Add missing unset optional value handling. by @RileyWen in https://github.com/PKUHPC/CraneSched/pull/468

**Bug Fixes:**
* Fix cacct complete task allocCPU is 0  when ctld restart by @1daidai1 in https://github.com/PKUHPC/CraneSched/pull/449
* Fix: fix cpu qos limit. by @NamelessOIer in https://github.com/PKUHPC/CraneSched/pull/455
* fix cacct priority val error by @1daidai1 in https://github.com/PKUHPC/CraneSched/pull/414
* Fix: remove __ERR_CODE_COUNT by @NamelessOIer in https://github.com/PKUHPC/CraneSched/pull/437

### 2025-January-24

[v1.1.0](https://github.com/PKUHPC/CraneSched/releases/tag/V1.1.0)

**New Features：**
* Add X11 forwarding
* Add modify the default user account
* User QoS Resource Limits
* Add multiple GID support
* Crun support pty 
* Add a remote call for task completion for plugins running on craned 
* Feat: Add ascend support and refactor
* Feat: Support cgroupv2
* feat: Add CRANE_USE_SYSTEM_LIBCGROUP
* Feat: Add GitHub Action for Building and Packaging

**Enhancements：**
* Scheduling Algorithm Optimization
* optimize batch hold/release
* Refactor: Replace libevent with libuvw in Craned
* Separate Authentication and Modification in AccountManager 
* Refactor: Detect proxy environment variable on daemon start

**Bug Fixes:**
* fix: Add nullptr checks in DestroyCgroupHookAsync call
* Bugfix/bpf compilation
* Fix race condition in setuid
* Fix libcgroup configuring and DEB packaging size
* Fix Skip Link-Local IPv6 Address
* Bugfix: Check permission when update node 
* fix: Exit on node configured without any partition.
* fix: Fix sigsegv in cranectld 
* Fix free a locked lock when release cgroup
* Bugfix: Fetch resource from total instead of available 
* Bugfix: empty CRANE_PARTITION environment variable when task using default partition.

### 2024-October-24
[v1.0.0](https://github.com/PKUHPC/CraneSched/releases/tag/v1.0.0)

**Adds:**
* Job Monitor Hook
* Support for Plugin Module
* Device Support
* Improvement of Node Selection Strategy in Scheduling Algorithm
* Support for IPV6
* Resource Management and Job Management