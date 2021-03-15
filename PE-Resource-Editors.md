Some malware samples use resources to store configuration files or additional payloads in the .rsrc section. Normally you see calls to functions like `FindResource`, `LoadResource`, etc. A good example is [HDDCryptor/Mamba ransomware](https://blog.trendmicro.com/trendlabs-security-intelligence/hddcryptor-updates-still-credible-threat/).

## [Resource Hacker](http://www.angusj.com/resourcehacker/)

ResHack is a must. It can do literally anything related to PE resources, including compiling and decompiling RC scripts and extracting resources. It also runs from the command-line.