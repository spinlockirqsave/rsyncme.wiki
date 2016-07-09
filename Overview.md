# rsyncme

rsyncme is a simple rsync algorithm implementation based on Tridgell A., "Efficient Algorithms for Sorting and Synchronization", 1999. Main features of this implementation are simplicity of use, speed and robustness. Rsyncme uses [twlist](https://github.com/spinlockirqsave/twlist) implementations of list, queue and hashtable based on Linux kernel code of [list](http://lxr.free-electrons.com/source/include/linux/list.h) and [hash](http://lxr.free-electrons.com/source/include/linux/hashtable.h).
Project is in alpha version as of now, having local synchronization implemented. After it is thoroughly tested, we switch to 0.1.3 version in which remote synchronization will be completed. 0.2.0 will be the first beta release of rsyncme.



## Roadmap

```

version     description

0.1.1       Added cmocka support for testing.

0.1.2       Current version is 0.1.2. The main goal to complete in this version
            is local synchronization. After this is implemented and white-box tested then it is
            possible to implement remote synchronization in version 0.1.3.

0.1.3       Remote synchronization.

0.1.4       White-box testing of 0.1.3.

0.1.5       Regression testing.

0.1.6       Integration testing.

...

0.2.0       First beta release.

...

1.0.0       First GA (public) release.

```



## Download, build, install

In simplest form

```
$ git clone --recursive https://bitbucket.org/piotrgregor/rsyncme.git
$ cd rsyncme/src
$ make

+ OPTIONAL
To run all test suites (tests depend on cmocka, which depends on cmake, so be sure to have them installed first, run
    bash install_cmocka.sh cmocka
or read README for detailed instructions):

$ make test
$ make test-check

```
Please read the [README](https://bitbucket.org/piotrgregor/rsyncme/overview) file for details.



## Online documentation

[doc](https://bitbucket.org/piotrgregor/rsyncme/wiki/Documentation)


## Quick links


Project website: [https://bitbucket.org/piotrgregor/rsyncme](https://bitbucket.org/piotrgregor/rsyncme)


Mirror: [https://github.com/spinlockirqsave/rsyncme/wiki](https://github.com/spinlockirqsave/rsyncme/wiki)


### Notes

Should you have any questions about this project, any needs or suggestions of improvements, please do let me know by sending an email to <piotrek.gregor at gmail.com> and prefixing topic with 'rsyncme'. I am always more than happy to get this feedback.


### Author

Piotr Gregor < piotrek.gregor at gmail.com >


### Want to help?

[gofundme.com/rsyncme](https://www.gofundme.com/rsyncme)

![](https://bitbucket.org/repo/5rMo5j/images/3562642089-osi_logo_1.png https://opensource.org)
![](http://www.codetriage.com/spinlockirqsave/rsyncme/badges/users.svg)
