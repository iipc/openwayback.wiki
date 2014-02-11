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


---
One of the critical parts of any production quality software is a strong regression testing suite. This allows automated testing to be used to ensure that the critical functionality of the system has not been compromised by any changes added to the software, and brings confidence to the release process. This is also one area where the current Wayback source code is recognised as lacking.

The idea is simple. We create an software suite that contains example web resources, and use this to create WARC and ARC files with known properties. For example, the web resources can each be designed to exercise a particular web format or feature, and marked up appropriately. While create the WARC and ARC files, we can also easily collect screenshots of the original resources being served using an automated browser. This suite of test data and metadata can then be exploited by OpenWayback.

Whenever a developer suggests a change to OpenWayback, we can automatically fire up a Wayback machine pointing at the test data, and run a series of tests that probe whether the expected behaviour has been met. If any of the behaviour has been broken by the change, the changes to the code will be rejected. Thus, by creating a corpus of web archiving test data and using it to create a service-level test suite for OpenWayback, we can proceed to develop the code with far more confidence that the IIPC members will be able to get what they need from it.

Similarly, the creation of the test-suite would also open the door to a similar level of regression testing for Heritrix3 in the future.

Test corpora and test suites are a valuable thing for organisations like the IIPC to invest in. As well as bringing stability to current tools, they also provide a benchmark against with other tools can be judged and so, with luck, will outlive the tools they are built for. Also, as they are built around the functionality we wish the tools to perform, rather than around the tools themselves, creation of the tests does not require extremely deep knowledge of specific tools (e.g. Heritrix3, Wayback), and indeed this lack of familiarity may act as an advantage by helping to expose hidden assumptions.

Test suites have the further advantage of being something that can be grown over time – i.e. they do not need massive up-front investment, but rather can be built over time, adding in new features and coverage as resources allow.  
---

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