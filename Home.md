Welcome to the Unix-and-Shell-Programming-16CS33-Assignment wiki!
command name - journalctl
command description :
       journalctl may be used to query the contents of the systemd(1) journal as written by systemd-journald.service(8).
If called without parameters, it will show the full contents of the journal, starting with the oldest entry collected.

       If one or more match arguments are passed, the output is filtered accordingly. A match is in the format "FIELD=VALUE", e.g.  "_SYSTEMD_UNIT=httpd.service", referring to the components of a
       structured journal entry. See systemd.journal-fields(7) for a list of well-known fields. If multiple matches are specified matching different fields, the log entries are filtered by both,
       i.e. the resulting output will show only entries matching all the specified matches of this kind. If two matches apply to the same field, then they are automatically matched as alternatives,
       i.e. the resulting output will show entries matching any of the specified matches for the same field. Finally, the character "+" may appear as a separate word between other terms on the
       command line. This causes all matches before and after to be combined in a disjunction (i.e. logical OR).

       As shortcuts for a few types of field/value matches, file paths may be specified. If a file path refers to an executable file, this is equivalent to an "_EXE=" match for the canonicalized
       binary path. Similarly, if a path refers to a device node then match is added for the kernel name of the device ("_KERNEL_DEVICE="). Also, matches for the kernel names of all the parent
       devices are added automatically. Device node paths are not stable across reboots, therefore match for the current boot id ("_BOOT_ID=") is always added as well. Note that only the log entries
       for the existing device nodes maybe queried by providing path to the device node.

       Additional constraints may be added using options --boot, --unit=, etc., to further limit what entries will be shown (logical AND).

       Output is interleaved from all accessible journal files, whether they are rotated or currently being written, and regardless of whether they belong to the system itself or are accessible user
       journals.

       The set of journal files which will be used can be modified using the --user, --system, --directory, and --file options, see below.

       All users are granted access to their private per-user journals. However, by default, only root and users who are members of a few special groups are granted access to the system journal and
       the journals of other users. Members of the groups "systemd-journal", "adm", and "wheel" can read all journal files. Note that the two latter groups traditionally have additional privileges
       specified by the distribution. Members of the "wheel" group can often perform administrative tasks.

       The output is paged through less by default, and long lines are "truncated" to screen width. The hidden part can be viewed by using the left-arrow and right-arrow keys. Paging can be
       disabled; see the --no-pager option and the "Environment" section below.

       When outputting to a tty, lines are colored according to priority: lines of level ERROR and higher are colored red; lines of level NOTICE and higher are highlighted; other lines are displayed
       normally.

option - m:
![option m](https://github.com/namitarbilagi/Unix-and-Shell-Programming-16CS33-Assignment/blob/master/Screenshot%20from%202018-09-18%2019-39-11.png?raw=true)

option - b:
![option b](https://github.com/namitarbilagi/Unix-and-Shell-Programming-16CS33-Assignment/blob/master/Screenshot%20from%202018-09-18%2019-39-11.png?raw=true)

option - q:
![option q](https://github.com/namitarbilagi/Unix-and-Shell-Programming-16CS33-Assignment/blob/master/Screenshot%20from%202018-09-18%2021-59-23.png?raw=true)

option - t:
![option t](https://github.com/namitarbilagi/Unix-and-Shell-Programming-16CS33-Assignment/blob/master/Screenshot%20from%202018-09-18%2022-07-40.png?raw=true)

option - u:
![option u](https://github.com/namitarbilagi/Unix-and-Shell-Programming-16CS33-Assignment/blob/master/Screenshot%20from%202018-09-18%2022-27-34.png?raw=true)

Explanation of the output:
option m--merge
Show entries interleaved from all available journals, including remote ones.
option b-[ID][±offset], --boot=[ID][±offset]
Show messages from a specific boot. This will add a match for "_BOOT_ID=".
The argument may be empty, in which case logs for the current boot will be shown.
If the boot ID is omitted, a positive offset will look up the boots starting from the beginning of the journal, and an equal-or-less-than zero offset will look up boots starting from the end of the journal. Thus, 1 means the first boot found in the journal in chronological order, 2 the second and so on; while -0 is the last boot, -1 the boot before last, and so on. an empty offset is equivalent to specifying -0, except when the current boot is not the last boot (e.g. because --directory was specified to look at logs from a different machine).
If the 32-character ID is specified, it may optionally be followed by offset which identifies the boot relative to the one given by boot ID. Negative values mean earlier boots and positive values mean later boots. If offset is not specified, a value of zero is assumed, and the logs for the boot given by ID are shown.
option q--quiet
Suppresses all info messages (i.e. "-- Logs begin at ...", "-- Reboot --"), any warning messages regarding inaccessible system journals when run as a normal user.
option t- --identifier=SYSLOG_IDENTIFIER
Show messages for the specified syslog identifier SYSLOG_IDENTIFIER.This parameter can be specified multiple times.
option u- --unit=UNIT|PATTERN
Show messages for the specified systemd unit UNIT (such as a service unit), or for any of the units matched by PATTERN. If a pattern is specified, a list of unit names found in the journal is compared with the specified pattern and all that match are used. For each unit name, a match is added for messages from the unit ("_SYSTEMD_UNIT=UNIT"), along with additional matches for messages from systemd and messages about coredumps for the specified unit.This parameter can be specified multiple times.





          



