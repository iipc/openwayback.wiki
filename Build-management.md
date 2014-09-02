## Continuous Integration

We use [Travis CI][1] for continuous integration, not just for [OpenWayback][2], but also for the other projects that depends upon: [Commons Web][3] and [Access Control][4].

Also, the default CI configuration has been extended so that each commit to the 'master' branch of the IIPC repositories lead to a deployed SNAPSHOT release. This requires suitable authorisation credentials, which form part of the shared configuration [in the iipc/travis repo][5].

[1]: https://travis-ci.org/
[2]: https://travis-ci.org/ukwa/openwayback
[3]: https://travis-ci.org/iipc/iipc-web-commons
[4]: https://travis-ci.org/iipc/iipc-web-access-control
[5]: https://github.com/iipc/travis
[6]: https://issues.sonatype.org/browse/OSSRH-5333
[7]: https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide