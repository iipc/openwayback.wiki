Proposal: 
An automated test suite for code regression and integration testing, index generation and APIs in support of web archive replay functionality.

Benefits:
* To provide consistency of testing and secure the Wayback release process
* IIPC/Open Wayback community does not need to invest significant amounts of time to test Wayback for each release
* Test suite can be built up over time – small initial investment which can be built on if successful
* As a test suite for the API functionality, this test suite could outlive the Wayback tool
* Focus on the APIs rather than the Wayback UI more likely to result in effective real world testing
* If successful this model could also be applied to Heritrix
As a quantitative measure of the benefits it is envisaged that this tool would save each institution deploying Wayback in production at least one round of testing (deployment to the test environment) per Wayback release. Collectively for IIPC members, this would mean the cost of the project would be recouped in the first release of OpenWayback to production. (Assumes each Wayback testing cycle requires 4 mandays effort and 10 IIPC members release version 2.0.0 into production).

Approach:
* Generate Wayback indexes for a fixed body of ARC and WARC files from example web resources covering a wide range of formats and features.
* Collect metadata describing the expected behaviour, up to and including screenshots of the original outputs from the API and the new outputs for comparison.
The core test suite would focus on the Wayback APIs – so it would test that all end points behave as expected.

## Outline

The idea is to have an automated test suite that helps us test OpenWayback, so that releases and refactoring can be carried out with more confidence.

It is not intended to be a full Java API test suite - that's what unit tests are for! The aim to support deployment and system-integration level testing.

### Test areas

* Can load ARC/WARC/ARC.GZ/WARC.GZ created by H1, H3, wget 1.14  (c.f. that issue), warcprox, LAP, etc.
* Can cope with deduplicated WARCs, of various kinds:
    * URL-sensitive or URL-agnostic with or without headers in the de-dup record, so four combinations.
    * Plus WARC-Refers-To: pointing for filename variations?
    * TODO Add list of different WARC structures for doing this that are 'in the wild', not just the spec. ones.
* API tests:
    * XMLQuery API
    * CDX-server API
    * Memento API 