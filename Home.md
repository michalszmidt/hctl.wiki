```
    __            __     __
   / /_   _____  / /_   / /
  / __ \ / ___/ / __/  / / 
 / / / // /__  / /_   / /  
/_/ /_/ \___/  \__/  /_/   
```

# About
I collect hostlists from many sources for my dns.
However, manipulating on > 10 lists when it comes to copy-paste is no fun. (In my case ~60)

Especially that many of them are assembled from another.
I needed small cool tool written in non-script language to just preprocess my list for service.

I wrote a draft in Java (as I knew it has perfect stream interface for lazy processing).
So i had to make decision, use graalvm native-image or find other language.

native image is not possible to run on FreeBSD, and making this tool more advanced could produce huge amount of bloat. 
So decided to use go. However go doesn't have inbuilt streams. After some tries I gave up. Then I found rust. 

Rust has comparable interface to streams called iterator. Its extensible.
So I rewrote current work in rust. yay!

# [Installation](https://github.com/michalszmidt/hctl/wiki/Installation)

# [Usage](https://github.com/michalszmidt/hctl/wiki/Usage)
### [- Options](https://github.com/michalszmidt/hctl/wiki/Usage#options)
### [- Examples](https://github.com/michalszmidt/hctl/wiki/Usage#examples)

# [Manual](https://github.com/michalszmidt/hctl/wiki/Manual)
### [- Supported Formats](https://github.com/michalszmidt/hctl/wiki/Manual#supported-formats)