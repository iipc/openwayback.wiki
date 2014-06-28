# Introduction

This document describes step-by-step configuration of separate access points for individual collections. Every collection is a set of ARC/WARC files that is indexed in CDX files. To save the storage space, ARC/WARC files can be compressed and have file extension ``.arc.gz`` or ``.warc.gz``.

To illustrate the step-by-step configuration, we will take an example where we have two collections namely ``art`` and ``news``. Each of the collections have couple of ``.warc.gz`` files (could be other supported formats as well). Suppose these collections are stored in the following directory structure:

```
$ tree /archives
/archives
└── collections
    ├── art
    │   ├── art-20140313083412-000.warc.gz
    │   └── art-20140422132637-001.warc.gz
    └── news
        ├── news-20140315112738-000.warc.gz
        └── news-20140418034624-001.warc.gz
```

[A work in progress...]