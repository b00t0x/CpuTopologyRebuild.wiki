1. Use debug version of [Lilu](https://github.com/acidanthera/Lilu/releases/tag/1.7.0) and CpuTopologyRebuild.
2. Add `liludump=10` `-ctrdbg` boot args.
3. After boot, get `/var/log/Lilu_XXXX.txt`
4. If you encountered boot failure with CpuTopologyRebuild, add `-ctrprt` boot arg and get log.  
With this boot arg, kext only outputs logs and does not modify the actual CPU topology.

You may get log file like this.
```
...
CpuTopologyRebuild       ctr: @ topoParms:
CpuTopologyRebuild       ctr: @   nPackages           =   1
CpuTopologyRebuild       ctr: @   nPDiesPerPackage    =   1 | nLDiesPerPackage    =   1
CpuTopologyRebuild       ctr: @   nPCoresPerPackage   = 128 | nLCoresPerPackage   =  20
CpuTopologyRebuild       ctr: @   nPCoresPerDie       = 128 | nLCoresPerDie       =  20
CpuTopologyRebuild       ctr: @   nPThreadsPerPackage = 128 | nLThreadsPerPackage =  20
CpuTopologyRebuild       ctr: @   nPThreadsPerDie     = 128 | nLThreadsPerDie     =  20
CpuTopologyRebuild       ctr: @   nPThreadsPerCore    =   1 | nLThreadsPerCore    =   1
CpuTopologyRebuild       ctr: @ ---- CPU topology before rebuild ----
CpuTopologyRebuild       ctr: @ CPU: physical_cpu_max=20, logical_cpu_max=20
CpuTopologyRebuild       ctr: @ Pkg->Die->Core->lcpu chain:
CpuTopologyRebuild       ctr: @ Pkg(0xffffff850399ba00): ppkg_num=0, lpkg_num=0, num_dies=1
CpuTopologyRebuild       ctr: @   Die(0xffffff850399ba58): pdie_num=0, ldie_num=0, num_cores=20
CpuTopologyRebuild       ctr: @     Core(0xffffff85039ad9c0): pcore_num=19, lcore_num=19, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9422c0): pnum=62, lnum= 0, cpu_num=19, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039ad298): pcore_num=18, lcore_num=18, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9410c0): pnum=60, lnum= 0, cpu_num=18, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039839c0): pcore_num=17, lcore_num=17, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93fec0): pnum=58, lnum= 0, cpu_num=17, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff8503983298): pcore_num=16, lcore_num=16, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93ecc0): pnum=56, lnum= 0, cpu_num=16, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039939c0): pcore_num=15, lcore_num=15, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93dac0): pnum=54, lnum= 0, cpu_num=15, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff8503993298): pcore_num=14, lcore_num=14, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93c8c0): pnum=52, lnum= 0, cpu_num=14, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039a29c0): pcore_num=13, lcore_num=13, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93b6c0): pnum=50, lnum= 0, cpu_num=13, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039a2298): pcore_num=12, lcore_num=12, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93a4c0): pnum=48, lnum= 0, cpu_num=12, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039a19c0): pcore_num=11, lcore_num=11, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9392c0): pnum=41, lnum= 0, cpu_num=11, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039a1298): pcore_num=10, lcore_num=10, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9380c0): pnum=40, lnum= 0, cpu_num=10, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039899c0): pcore_num= 9, lcore_num= 9, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f936ec0): pnum=33, lnum= 0, cpu_num= 9, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff8503989298): pcore_num= 8, lcore_num= 8, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f935cc0): pnum=32, lnum= 0, cpu_num= 8, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039909c0): pcore_num= 7, lcore_num= 7, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f934ac0): pnum=25, lnum= 0, cpu_num= 7, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff8503990298): pcore_num= 6, lcore_num= 6, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9338c0): pnum=24, lnum= 0, cpu_num= 6, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039959c0): pcore_num= 5, lcore_num= 5, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9326c0): pnum=17, lnum= 0, cpu_num= 5, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff8503995298): pcore_num= 4, lcore_num= 4, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9314c0): pnum=16, lnum= 0, cpu_num= 4, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039979c0): pcore_num= 3, lcore_num= 3, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9302c0): pnum= 9, lnum= 0, cpu_num= 3, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff8503997298): pcore_num= 2, lcore_num= 2, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92f0c0): pnum= 8, lnum= 0, cpu_num= 2, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff85039827d0): pcore_num= 1, lcore_num= 1, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92dec0): pnum= 1, lnum= 0, cpu_num= 1, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff850399baa0): pcore_num= 0, lcore_num= 0, num_lcpus=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92ccc0): pnum= 0, lnum= 0, cpu_num= 0, primary=1, master=1
CpuTopologyRebuild       ctr: @ Pkg->Die->lcpu chain:
CpuTopologyRebuild       ctr: @ Pkg(0xffffff850399ba00): ppkg_num=0, lpkg_num=0, num_dies=1
CpuTopologyRebuild       ctr: @   Die(0xffffff850399ba58): pdie_num=0, ldie_num=0, num_cores=20
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9422c0): pnum=62, lnum= 0, cpu_num=19, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9410c0): pnum=60, lnum= 0, cpu_num=18, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93fec0): pnum=58, lnum= 0, cpu_num=17, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93ecc0): pnum=56, lnum= 0, cpu_num=16, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93dac0): pnum=54, lnum= 0, cpu_num=15, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93c8c0): pnum=52, lnum= 0, cpu_num=14, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93b6c0): pnum=50, lnum= 0, cpu_num=13, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93a4c0): pnum=48, lnum= 0, cpu_num=12, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9392c0): pnum=41, lnum= 0, cpu_num=11, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9380c0): pnum=40, lnum= 0, cpu_num=10, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f936ec0): pnum=33, lnum= 0, cpu_num= 9, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f935cc0): pnum=32, lnum= 0, cpu_num= 8, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f934ac0): pnum=25, lnum= 0, cpu_num= 7, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9338c0): pnum=24, lnum= 0, cpu_num= 6, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9326c0): pnum=17, lnum= 0, cpu_num= 5, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9314c0): pnum=16, lnum= 0, cpu_num= 4, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9302c0): pnum= 9, lnum= 0, cpu_num= 3, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92f0c0): pnum= 8, lnum= 0, cpu_num= 2, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92dec0): pnum= 1, lnum= 0, cpu_num= 1, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92ccc0): pnum= 0, lnum= 0, cpu_num= 0, primary=1, master=1
CpuTopologyRebuild       ctr: @ Pkg->Core chain:
CpuTopologyRebuild       ctr: @ Pkg(0xffffff850399ba00): ppkg_num=0, lpkg_num=0, num_dies=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039ad9c0): pcore_num=19, lcore_num=19, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039ad298): pcore_num=18, lcore_num=18, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039839c0): pcore_num=17, lcore_num=17, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff8503983298): pcore_num=16, lcore_num=16, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039939c0): pcore_num=15, lcore_num=15, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff8503993298): pcore_num=14, lcore_num=14, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039a29c0): pcore_num=13, lcore_num=13, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039a2298): pcore_num=12, lcore_num=12, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039a19c0): pcore_num=11, lcore_num=11, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039a1298): pcore_num=10, lcore_num=10, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039899c0): pcore_num= 9, lcore_num= 9, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff8503989298): pcore_num= 8, lcore_num= 8, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039909c0): pcore_num= 7, lcore_num= 7, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff8503990298): pcore_num= 6, lcore_num= 6, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039959c0): pcore_num= 5, lcore_num= 5, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff8503995298): pcore_num= 4, lcore_num= 4, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039979c0): pcore_num= 3, lcore_num= 3, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff8503997298): pcore_num= 2, lcore_num= 2, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039827d0): pcore_num= 1, lcore_num= 1, num_lcpus=1
CpuTopologyRebuild       ctr: @     Core(0xffffff850399baa0): pcore_num= 0, lcore_num= 0, num_lcpus=1
CpuTopologyRebuild       ctr: @ Pkg->lcpu chain:
CpuTopologyRebuild       ctr: @ Pkg(0xffffff850399ba00): ppkg_num=0, lpkg_num=0, num_dies=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9422c0): pnum=62, lnum= 0, cpu_num=19, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9410c0): pnum=60, lnum= 0, cpu_num=18, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93fec0): pnum=58, lnum= 0, cpu_num=17, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93ecc0): pnum=56, lnum= 0, cpu_num=16, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93dac0): pnum=54, lnum= 0, cpu_num=15, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93c8c0): pnum=52, lnum= 0, cpu_num=14, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93b6c0): pnum=50, lnum= 0, cpu_num=13, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93a4c0): pnum=48, lnum= 0, cpu_num=12, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9392c0): pnum=41, lnum= 0, cpu_num=11, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9380c0): pnum=40, lnum= 0, cpu_num=10, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f936ec0): pnum=33, lnum= 0, cpu_num= 9, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f935cc0): pnum=32, lnum= 0, cpu_num= 8, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f934ac0): pnum=25, lnum= 0, cpu_num= 7, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9338c0): pnum=24, lnum= 0, cpu_num= 6, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9326c0): pnum=17, lnum= 0, cpu_num= 5, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9314c0): pnum=16, lnum= 0, cpu_num= 4, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9302c0): pnum= 9, lnum= 0, cpu_num= 3, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92f0c0): pnum= 8, lnum= 0, cpu_num= 2, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92dec0): pnum= 1, lnum= 0, cpu_num= 1, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92ccc0): pnum= 0, lnum= 0, cpu_num= 0, primary=1, master=1
CpuTopologyRebuild       ctr: @ Apic ID 00 -> P-Core
CpuTopologyRebuild       ctr: @ Apic ID 01 -> P-Core(HT)
CpuTopologyRebuild       ctr: @ Apic ID 08 -> P-Core
CpuTopologyRebuild       ctr: @ Apic ID 09 -> P-Core(HT)
CpuTopologyRebuild       ctr: @ Apic ID 16 -> P-Core
CpuTopologyRebuild       ctr: @ Apic ID 17 -> P-Core(HT)
CpuTopologyRebuild       ctr: @ Apic ID 24 -> P-Core
CpuTopologyRebuild       ctr: @ Apic ID 25 -> P-Core(HT)
CpuTopologyRebuild       ctr: @ Apic ID 32 -> P-Core
CpuTopologyRebuild       ctr: @ Apic ID 33 -> P-Core(HT)
CpuTopologyRebuild       ctr: @ Apic ID 40 -> P-Core
CpuTopologyRebuild       ctr: @ Apic ID 41 -> P-Core(HT)
CpuTopologyRebuild       ctr: @ Apic ID 48 -> E-Core
CpuTopologyRebuild       ctr: @ Apic ID 50 -> E-Core
CpuTopologyRebuild       ctr: @ Apic ID 52 -> E-Core
CpuTopologyRebuild       ctr: @ Apic ID 54 -> E-Core
CpuTopologyRebuild       ctr: @ Apic ID 56 -> E-Core
CpuTopologyRebuild       ctr: @ Apic ID 58 -> E-Core
CpuTopologyRebuild       ctr: @ Apic ID 60 -> E-Core
CpuTopologyRebuild       ctr: @ Apic ID 62 -> E-Core
CpuTopologyRebuild       ctr: @ 6 P-Cores + 8 E-Cores
CpuTopologyRebuild       ctr: @ ---- CPU topology after rebuild ----
CpuTopologyRebuild       ctr: @ CPU: physical_cpu_max=6, logical_cpu_max=20
CpuTopologyRebuild       ctr: @ Pkg->Die->Core->lcpu chain:
CpuTopologyRebuild       ctr: @ Pkg(0xffffff850399ba00): ppkg_num=0, lpkg_num=0, num_dies=1
CpuTopologyRebuild       ctr: @   Die(0xffffff850399ba58): pdie_num=0, ldie_num=0, num_cores= 6
CpuTopologyRebuild       ctr: @     Core(0xffffff85039a1298): pcore_num= 5, lcore_num= 5, num_lcpus=3
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9422c0): pnum=62, lnum= 2, cpu_num=19, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9392c0): pnum=41, lnum= 1, cpu_num=11, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9380c0): pnum=40, lnum= 0, cpu_num=10, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff8503989298): pcore_num= 4, lcore_num= 4, num_lcpus=3
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9410c0): pnum=60, lnum= 2, cpu_num=18, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f936ec0): pnum=33, lnum= 1, cpu_num= 9, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f935cc0): pnum=32, lnum= 0, cpu_num= 8, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff8503990298): pcore_num= 3, lcore_num= 3, num_lcpus=3
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93fec0): pnum=58, lnum= 2, cpu_num=17, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f934ac0): pnum=25, lnum= 1, cpu_num= 7, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9338c0): pnum=24, lnum= 0, cpu_num= 6, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff8503995298): pcore_num= 2, lcore_num= 2, num_lcpus=3
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93ecc0): pnum=56, lnum= 2, cpu_num=16, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9326c0): pnum=17, lnum= 1, cpu_num= 5, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9314c0): pnum=16, lnum= 0, cpu_num= 4, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff8503997298): pcore_num= 1, lcore_num= 1, num_lcpus=4
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93dac0): pnum=54, lnum= 3, cpu_num=15, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93c8c0): pnum=52, lnum= 2, cpu_num=14, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9302c0): pnum= 9, lnum= 1, cpu_num= 3, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92f0c0): pnum= 8, lnum= 0, cpu_num= 2, primary=0, master=0
CpuTopologyRebuild       ctr: @     Core(0xffffff850399baa0): pcore_num= 0, lcore_num= 0, num_lcpus=4
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93b6c0): pnum=50, lnum= 3, cpu_num=13, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93a4c0): pnum=48, lnum= 2, cpu_num=12, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92dec0): pnum= 1, lnum= 1, cpu_num= 1, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92ccc0): pnum= 0, lnum= 0, cpu_num= 0, primary=1, master=1
CpuTopologyRebuild       ctr: @ Pkg->Die->lcpu chain:
CpuTopologyRebuild       ctr: @ Pkg(0xffffff850399ba00): ppkg_num=0, lpkg_num=0, num_dies=1
CpuTopologyRebuild       ctr: @   Die(0xffffff850399ba58): pdie_num=0, ldie_num=0, num_cores= 6
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9422c0): pnum=62, lnum= 2, cpu_num=19, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9392c0): pnum=41, lnum= 1, cpu_num=11, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9380c0): pnum=40, lnum= 0, cpu_num=10, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9410c0): pnum=60, lnum= 2, cpu_num=18, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f936ec0): pnum=33, lnum= 1, cpu_num= 9, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f935cc0): pnum=32, lnum= 0, cpu_num= 8, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93fec0): pnum=58, lnum= 2, cpu_num=17, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f934ac0): pnum=25, lnum= 1, cpu_num= 7, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9338c0): pnum=24, lnum= 0, cpu_num= 6, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93ecc0): pnum=56, lnum= 2, cpu_num=16, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9326c0): pnum=17, lnum= 1, cpu_num= 5, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9314c0): pnum=16, lnum= 0, cpu_num= 4, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93dac0): pnum=54, lnum= 3, cpu_num=15, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93c8c0): pnum=52, lnum= 2, cpu_num=14, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9302c0): pnum= 9, lnum= 1, cpu_num= 3, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92f0c0): pnum= 8, lnum= 0, cpu_num= 2, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93b6c0): pnum=50, lnum= 3, cpu_num=13, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93a4c0): pnum=48, lnum= 2, cpu_num=12, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92dec0): pnum= 1, lnum= 1, cpu_num= 1, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92ccc0): pnum= 0, lnum= 0, cpu_num= 0, primary=1, master=1
CpuTopologyRebuild       ctr: @ Pkg->Core chain:
CpuTopologyRebuild       ctr: @ Pkg(0xffffff850399ba00): ppkg_num=0, lpkg_num=0, num_dies=1
CpuTopologyRebuild       ctr: @     Core(0xffffff85039a1298): pcore_num= 5, lcore_num= 5, num_lcpus=3
CpuTopologyRebuild       ctr: @     Core(0xffffff8503989298): pcore_num= 4, lcore_num= 4, num_lcpus=3
CpuTopologyRebuild       ctr: @     Core(0xffffff8503990298): pcore_num= 3, lcore_num= 3, num_lcpus=3
CpuTopologyRebuild       ctr: @     Core(0xffffff8503995298): pcore_num= 2, lcore_num= 2, num_lcpus=3
CpuTopologyRebuild       ctr: @     Core(0xffffff8503997298): pcore_num= 1, lcore_num= 1, num_lcpus=4
CpuTopologyRebuild       ctr: @     Core(0xffffff850399baa0): pcore_num= 0, lcore_num= 0, num_lcpus=4
CpuTopologyRebuild       ctr: @ Pkg->lcpu chain:
CpuTopologyRebuild       ctr: @ Pkg(0xffffff850399ba00): ppkg_num=0, lpkg_num=0, num_dies=1
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9422c0): pnum=62, lnum= 2, cpu_num=19, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9392c0): pnum=41, lnum= 1, cpu_num=11, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9380c0): pnum=40, lnum= 0, cpu_num=10, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9410c0): pnum=60, lnum= 2, cpu_num=18, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f936ec0): pnum=33, lnum= 1, cpu_num= 9, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f935cc0): pnum=32, lnum= 0, cpu_num= 8, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93fec0): pnum=58, lnum= 2, cpu_num=17, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f934ac0): pnum=25, lnum= 1, cpu_num= 7, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9338c0): pnum=24, lnum= 0, cpu_num= 6, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93ecc0): pnum=56, lnum= 2, cpu_num=16, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9326c0): pnum=17, lnum= 1, cpu_num= 5, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9314c0): pnum=16, lnum= 0, cpu_num= 4, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93dac0): pnum=54, lnum= 3, cpu_num=15, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93c8c0): pnum=52, lnum= 2, cpu_num=14, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f9302c0): pnum= 9, lnum= 1, cpu_num= 3, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92f0c0): pnum= 8, lnum= 0, cpu_num= 2, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93b6c0): pnum=50, lnum= 3, cpu_num=13, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f93a4c0): pnum=48, lnum= 2, cpu_num=12, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92dec0): pnum= 1, lnum= 1, cpu_num= 1, primary=0, master=0
CpuTopologyRebuild       ctr: @       lcpu(0xffffff800f92ccc0): pnum= 0, lnum= 0, cpu_num= 0, primary=1, master=1
...
```