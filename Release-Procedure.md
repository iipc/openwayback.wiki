Full details of how to perform releases are in the [Sonatype guide][7] - here we present a breakdown of the major steps, and add some additional details concerning documentation.

## Step 1: Credentials

Like SNAPSHOT releases, publication of releases requires SonaType credentials with access to the org.netpreserve namespace. In the case of [[Build management]], this can be done with static authorisation keys held in the [config](https://github.com/iipc/travis).

However, full releases must be performed manually, and so we must ensure that various users have the rights to do this. We can add comments on the [original ticket for that namespace][6] in order to request the appropriate permissions. 

[6]: https://issues.sonatype.org/browse/OSSRH-5333
[7]: https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide