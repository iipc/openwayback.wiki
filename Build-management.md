## Continuous Integration

We use [Travis CI][1] for continuous integration, not just for [OpenWayback][2], but also for the other projects that depends upon: [Commons Web][3] and [Access Control][4].

Also, the default CI configuration has been extended so that each commit to the 'master' branch of the IIPC repositories lead to a deployed SNAPSHOT release. The shared configuration is held [in the iipc/travis repo][5].

## Release Procedure

Like SNAPSHOT deployment, publication of releases requires SonaType credentials with access to the org.netpreserve namespace. You can use the comments on the [original ticket for that namespace][6] in order to request the appropriate permissions. Full details of how to perform releases are in the [Sonatype guide][7].

[1]: https://travis-ci.org/
[2]: https://travis-ci.org/ukwa/openwayback
[3]: https://travis-ci.org/iipc/iipc-web-commons
[4]: https://travis-ci.org/iipc/iipc-web-access-control
[5]: https://github.com/iipc/travis
[6]: https://issues.sonatype.org/browse/OSSRH-5333
[7]: https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide