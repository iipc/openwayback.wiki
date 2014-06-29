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

Suppose that our Wayback server has a domain name ``wayback.example.com`` and we want to setup three access points as follows:

* ``/art/`` access point only searches in the ``art`` collection.
* ``/news/`` access point only searches in the ``news`` collection.
* ``/all/`` access point searches in all the collections and gives the composite result.

# Indexing

Default Wayback server comes pre-configured to use ``BDB Index`` (Berkeley Data Base) that enables automatic indexing of small collection which is suitable for single access point. But for large scale collections with multiple access points, manually generated CDX indexing is preferred.

In this case we will need one or more CDX indexes for each collection along with path indexes. Path index is a simple sorted text file that has two columns separated by a TAB; the first column contains ARC/WARC file name and the second column contains corresponding full path to the file (or full path with the domain name if on a remote host). A utility called ``cdx-indexer`` is shipped with Wayback download (can be found in the ``bin`` directory) to generate CDX index from ARC/WARC files. For large collections we might want to write a script to automate the process of CDX generation while internally calling the shipped ``cdx-indexer`` script.

    [TODO: Write a separate guide to describe the CDX generation.]

Suppose that we have generated one CDX file and one path index file for the ``art`` collection and similarly for the ``news`` collection. There can be more than one CDX files for each collection, but for the sake of simplicity, we are keeping one CDX file per collection. We have also created an additional path index file that contains the file and path listing of both the collections (this can be created by merging the two path index files and sorting them). Suppose that our archives directory now has the following directory structure:

```
$ tree /archives
/archives
├── collections
│   ├── art
│   │   ├── art-20140313083412-000.warc.gz
│   │   └── art-20140422132637-001.warc.gz
│   └── news
│       ├── news-20140315112738-000.warc.gz
│       └── news-20140418034624-001.warc.gz
├── cdx-idx
│   ├── index-art.cdx
│   └── index-news.cdx
└── path-idx
    ├── art-path-idx.txt
    ├── news-path-idx.txt
    └── all-path-idx.txt
```
# Configuration

[A work in progress...]