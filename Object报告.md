## Obj List相关

```
            Class    Count      NumKB      MaxKB   ResExcKB  ResExcDedSysKB  ResExcShrSysKB  ResExcDedVidKB  ResExcShrVidKB     ResExcUnkKB
ABP_default_base_C        1      11.60      12.05       0.00            0.00            0.00            0.00            0.00            0.00
```

* `Class` 表示在该行所列出的对象的类型。
* `Count` 表示该类型的对象的数量。
* `NumKB` 表示该类型的对象总占用的内存大小，单位是 KB。
* `MaxKB` 表示该类型的对象的最大占用内存大小，单位是 KB。
* `ResExcKB` 表示该类型的对象在保留时，额外占用的内存大小，单位是 KB。`Reserved` 表示内存预留，而不是实际占用。当程序在执行中，需要更多的内存时，操作系统会保留足够的内存空间，以便程序使用。然而，这些保留的内存可能不是立刻使用的，因此在保留时记录的内存占用可能不是真实的内存使用情况。`ResExcKB` 表示额外占用的内存大小。
* `ResExcDedSysKB` 表示该类型的对象在保留时，额外占用的独占系统内存大小，单位是 KB。
* `ResExcShrSysKB` 表示该类型的对象在保留时，额外占用的共享系统内存大小，单位是 KB。
* `ResExcDedVidKB` 表示该类型的对象在保留时，额外占用的独占显存大小，单位是 KB。
* `ResExcShrVidKB` 表示该类型的对象在保留时，额外占用的共享显存大小，单位是 KB。
* `ResExcUnkKB` 表示该类型的对象在保留时，额外占用的未知类型的内存大小，单位是 KB。

---

```
75646 Objects (Total: 100.469M / Max: 106.857M / Res: 453.280M | ResDedSys: 71.329M / ResShrSys: 0.000M / ResDedVid: 250.108M / ResShrVid: 0.000M / ResUnknown: 131.843M)
```
是List的信息汇总

* `Total: 100.469M` 表示所有对象的总内存占用大小是100.469MB。
* `Max: 106.857M` 表示单个对象的最大内存占用是106.857MB。
* `Res: 453.280M` 表示这些对象保留的内存大小为453.280MB。
* `ResDedSys: 71.329M` 表示以独占方式保留的系统内存占用大小是71.329MB。
* `ResShrSys: 0.000M` 表示以共享方式保留的系统内存占用大小是0.000MB。
* `ResDedVid: 250.108M` 表示以独占方式保留的显存占用大小是250.108MB。
* `ResShrVid: 0.000M` 表示以共享方式保留的显存占用大小是0.000MB。
* `ResUnknown: 131.843M` 表示保留内存占用大小，但是未知是否是独占或共享，为131.843MB。