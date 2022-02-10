# Welcome to SEGUL Documentation

`segul` is an ultra-fast and memory efficient alignment tool. It allows to manipulate alignment dataset and generate sequence statistic for it. The app is written in Rust, a fast, memory safe, and data race free programming language. It is a compiled app with zero runtime dependency on MacOS and Windows, and only relies on the dependency that is provided by the OS ([GLIBC](https://www.gnu.org/software/libc/)) on Linux.

`segul`'s low memory footprint allows the app to run on a computer with limited RAM. In our test, `segul` can process >4000 UCE loci on Macbook Air 2015 with 4 Gb of RAM. It still does it faster than running a program using Biophyton library on a faster and more recent computer system equipped with a 12-core (24-thread) Ryzen 3900x CPU and 32 Gb of RAM.

This docs provide all details on using `segul`. Unlike the usage instruction in the `README` file, this documention assumes no/limited experience in using command line application.
