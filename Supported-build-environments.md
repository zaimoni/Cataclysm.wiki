Commits done by zaimoni should build without error under both Visual Studio/MSVC++ (almost all releases), and GCC 11.2.0/Makefile targeting Windows-hosted Debian since early August 2021.  Continuous integration is not yet a high priority (this depends on commit rate).

MingW64/GCC 8.1.0 was supported through C:Z 0.2.4 (Makefile.Windows), but is no longer supported.

The binary builds uploaded to the releases are done in Visual Studio/MSVC++ .

* November 7th 2021 and earlier are Visual Studio 2019.
* November 8th 2021 and later are Visual Studio 2021.